# Russian Text
5 files in python-scripts folder are related to Russian documents' pre-processing. The procedure includes:
* Converting pdf to docx: **cleanpdf.py, process_directory function**
* Creating large files to be uploaded on DeepL website: **cleanpdf.py, merge_docx_files**
* Recreating the original docx files: **docxtopdf.py**
* Converting docx files to pdfs: **docxtopdf.sh, pandoc_latex_template.yaml**

# RAG Pipeline
6 files in python-scripts folder are related to the RAG pipeline.
* Loading parameters : **parameters.py, config.json**
* Loading the embedding model : **get_embedding_function.py**
* Loading the LLM model : **get_llm_function.py**
* Creating the RAG chain : **get_rag_chain.py**
* Classe to create the final Conversational RAG chain : **ConversationalRagChain.py**

# Database
## Main Function Documentation

The `main()` function in the script serves as the entry point for managing the application's database. It provides command-line interface options to clear, reset, and populate the database using a specified configuration.

### Arguments

- **`--config`**: (Optional)  
  Type: `str`  
  Description: Specifies the name of the configuration used to populate the database. Configurations need to be filled in `config.json`.

- **`--reset`**: (Optional)  
  Action: `store_true`  
  Description: If this flag is set, the function will reset the database before populating it with the specified configuration. Resetting involves clearing the current data in the database (using the `clear_database` function) and then loading the new data.

- **`--clear`**: (Optional)  
  Action: `store_true`  
  Description: If this flag is set, the function will clear the database entirely. If the `--config` argument is also provided, the database will be cleared based on the specific subfolder related to the configuration.

### Functionality

1. **Clearing the Database (`--clear` flag)**:
    - When the `--clear` flag is used, the function clears the database.
    - If a configuration file is specified using the `--config` option, the database is cleared for the subfolder that matches the `EMBEDDING_MODEL` defined in the config.
    - The `clear_database` function is invoked to handle the clearing process.

2. **Resetting the Database (`--reset` flag) with a Configuration**:
    - If the `--reset` flag is combined with the `--config` option, the function will first clear the database subfolder specified by the configuration.
    - If the folder is not found, a `FolderNotFoundError` is caught, and an error message is printed.
    - After clearing, the function proceeds to load the documents, split them into chunks, and then add them to the database using the `add_to_chroma` function.

3. **Populating the Database**:
    - When only the `--config` option is provided without the `--reset` or `--clear` flags, the function populates the database directly based on the configuration specified.
    - The `load_documents` function is used to retrieve the data, which is then processed by `split_documents` into smaller chunks.
    - Finally, these chunks are added to the database using the `add_to_chroma` function.

### Example Usage

- **Clear the Database**:
  ```sh
  python script.py --clear
