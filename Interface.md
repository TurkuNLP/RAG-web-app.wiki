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

# HTML

The HTML structure defines the layout and content of the web interface for the SEUS RAG application. This section describes the main components and structure of the HTML file.

## Structure Overview

- **`<head>` Section**: 
  - **Meta Tags**: Includes character set and viewport settings to ensure proper rendering across different devices.
  - **Title**: The title of the web page is set to "TurkuNLP RAG".
  - **Favicon**: A favicon is loaded from the `/static/img/utu_logo.png` path.
  - **Stylesheets**: Multiple CSS files are linked to provide the visual styling, including Bootstrap and custom CSS files (e.g., `base.css`, `chatbox.css`, `sidebar-common.css`).

- **`<body>` Section**:
  - **Overlay and Background Elements**: Includes an overlay and a background element for use in modal dialogs or transitions.
  - **Left Sidebar**: 
    - Contains navigation items such as settings, chat history, and database management.
    - Settings allow users to configure the search type, embedding model, and LLM model.
    - Chat history and database sections are collapsible, with toggles to expand or collapse the content.
  - **Chatbox**: 
    - A central container that holds the chat interface where users can type messages and view responses.
    - The chatbox is placed within a Bootstrap card element, with a text area for user input and a send button.
  - **Right Sidebar**:
    - Displays retrieved text chunks and allows users to view or download associated documents.
    - Similar to the left sidebar, this section is collapsible and contains contextual information related to the chat queries.

## Key Elements

- **Navigation and Sidebars**:
  - **Left Sidebar**: Handles settings and configuration for the application. It uses Bootstrap's accordion and card components to organize settings into collapsible sections.
  - **Right Sidebar**: Displays context-related information retrieved from the documents. This sidebar also uses Bootstrap's accordion components.

- **Chat Interface**:
  - The chat interface is designed to be user-friendly, with a textarea for user input and a button to send messages.
  - Responses and context information are displayed dynamically within the chatbox.

## External Resources

- **Bootstrap**: The interface relies on Bootstrap for responsive design and styling.
- **Font Awesome**: Icons are provided via Font Awesome, enhancing the visual elements like buttons and menu toggles.

## Scripts and Interaction

- **JavaScript**: The HTML includes external scripts for PDF.js (for PDF handling) and custom JavaScript (`script.js`) to handle dynamic interactions and API calls.
- **Tooltips**: Information icons within the settings use Bootstrap's tooltip functionality to provide additional context to the user.

## Customization

The HTML template is designed to be flexible and can be easily customized by modifying the associated CSS and JavaScript files. Key areas of customization include:

- **Sidebar Items**: Additional settings or features can be added to the left or right sidebars.
- **Chatbox**: The appearance and behavior of the chat interface can be adjusted through CSS or JavaScript.
- **Icons and Branding**: Logos, icons, and other branding elements can be updated to match the organization's identity.

This HTML structure forms the backbone of the web interface, integrating with the CSS and JavaScript to provide a functional and visually appealing user experience.
