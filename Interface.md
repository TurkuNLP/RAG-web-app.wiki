This page describes the various parts of the web interface of the application, including the Python server, HTML, CSS, and JavaScript.

# Server Python

The Python server uses Flask to handle routes and serve the web interface. It is responsible for loading and interacting with the RAG (Retrieval-Augmented Generation) model and managing document files.

## Code Description

- **Initialization and Configuration**:
  - **`init_app()`**: Initializes the application by loading the configuration and setting up the file upload path.
  - **`load_rag(settings=None)`**: Loads the RAG (Retrieval-Augmented Generation) chain based on the specified configuration settings. If no settings are provided, default parameters are used.

- **Routes**:
  - **`/`**: Main route that renders the template.
  - **`/documents`**: GET route that returns a list of all available documents in the upload folder.
  - **`/documents/<document_name>`**: GET route that returns information about a specific document.
  - **`/files/<filename>`**: GET route that serves a specific file from the upload folder.
  - **`/get`**: POST route to get a response from the chat model based on the RAG chain.
  - **`/update-settings`**: POST route to update the RAG chain settings based on new configurations.
  - **`/clear_chat_history`**: POST route to clear the conversation history in the conversational chain.

## Usage

The server is started with the following command:
```sh
python {app_name}_app.py 
