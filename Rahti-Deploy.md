# Deploy RAG-web-app (FAISS) on Rahti

This guide deploys **TurkuNLP/RAG-web-app** on **Rahti (OpenShift)** using a **non-main branch**, persistent storage, and FAISS indexing.

---

## Prerequisites

- Rahti (CSC) access
- `oc` CLI installed
- GitHub repo: https://github.com/TurkuNLP/RAG-web-app
- Branch: `update/deployment`
- Local folder with documents to index
- Required API keys (OpenAI / HF / etc.)

---

## 1. Login to Rahti and select project

    oc login https://api.2.rahti.csc.fi:6443 --token=YOUR_TOKEN
    oc new-project seus-rag
    # or
    oc project seus-rag

---

## 2. Create the application from a specific branch

**Important:** `#update/deployment` ensures this is NOT `main`.

    oc new-app \
      --name=rag-web-app \
      --strategy=docker \
      https://github.com/TurkuNLP/RAG-web-app.git#update/deployment

Watch the build:

    oc logs -f bc/rag-web-app

---

## 3. Set runtime environment variables

Set the app configuration name (defines folder names):

    oc set env deploy/rag-web-app \
      APP_NAME=local \
      HOST=0.0.0.0 \
      PORT=8000

Create and apply secrets (example):

    oc create secret generic rag-secrets \
      --from-literal=OPENAI_API_KEY=xxxxx

    oc set data secret/rag-secrets HF_API_TOKEN=xxxx

    oc set env deploy/rag-web-app --from=secret/rag-secrets

---

## 4. Create persistent storage for FAISS and documents

FAISS must not use ephemeral storage.

### Create PVC

    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      name: rag-data
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 10Gi
    YAML
Apply it:

    oc apply -f pvc.yaml

---

### Mount PVC at `/app/data`

This results in:
- Docs → `/app/data/<appname>/`
- FAISS DB → `/app/data/database/<appname>/`

    oc set volume deploy/rag-web-app \
      --add --name=rag-data \
      --type=pvc \
      --claim-name=rag-data \
      --mount-path=/app/data

Wait for pod restart:

    oc rollout status deploy/rag-web-app

---

## 5. Upload documents to `data/<appname>/`

Get pod name:

    POD=$(oc get pod -l app=rag-web-app -o jsonpath='{.items[0].metadata.name}')

Create directories:

    oc rsh $POD mkdir -p \
      /app/data/$APP_NAME \
      /app/data/database/$APP_NAME

Upload local documents:

    oc rsync ./docs/ $POD:/app/data/$APP_NAME/

---

## 6. Build FAISS database using repo scripts

Rebuild the database (clean):

    oc rsh $POD \
      python -m python_script.populate_database \
      --config $APP_NAME \
      --reset

Verify:

    oc rsh $POD ls /app/data/database/$APP_NAME

---

## 7. Expose the service publicly

    oc expose svc/rag-web-app
    oc get route rag-web-app

---

## 8. Rebuilding after document updates

    oc rsync ./docs/ $POD:/app/data/$APP_NAME/
    oc rsh $POD python -m python_script.populate_database --config $APP_NAME --reset

---

## 9. Useful operational commands

Restart app:

    oc rollout restart deploy/rag-web-app

Shell into pod:

    oc rsh $POD

Check logs:

    oc logs deploy/rag-web-app

---

## Final Directory Layout

    /app
     └── data
         ├── local/
         │    └── *.pdf / *.txt / *.md
         └── database
              └── local/
                   └── faiss_index.*

---
