# Table of Contents

- [Overview](#overview)
- [App.py](#apppy)
- [document_content_extractor.py](#document_content_extractorpy)
- [content_extractor.py](#content_extractorpy)
- [utils.py](#utilspy)
- [document_reader.py](#document_readerpy)
- [config.ini](#configini)
- [closewise_parser_configurator.json](#closewise_parser_configuratorjson)


***


## Overview

Refer to the [Application Flowchart](https://github.com/atbasu/document-content-extractor/wiki/Application-Flowchart) for a visual overview.

## [App.py](https://github.com/atbasu/document-content-extractor/blob/master/app.py)

### Code Summary

The provided code section establishes a Flask app with several routes for processing and extracting content from files through OpenAI APIs. It includes a token authentication decorator and two main routes: one for processing text content from files and another for generating correction prompts based on request data. JWT tokens are employed for authentication.

### Function Descriptions

1. `token_required` (Line 15-30)
   - Decorator function for token authentication.
   - Parses and validates JWT tokens from request headers.
   - Executes the wrapped function if the token is valid.
   - Returns appropriate error responses for missing or invalid tokens.

2. `extract_content` (Line 33-36)
   - Asynchronous function for extracting content from files.
   - Calls the `run_app` function from the `document_content_extractor` module.
   - Returns the result of the content extraction.

3. `process_text` (Line 39-89)
   - Route function for processing text content from files.
   - Decorated with `token_required`.
   - Reads a file from the request and extracts logging information.
   - Saves the file temporarily, processes it asynchronously, and removes it.
   - Returns the result of the content extraction as a JSON response.

4. `process_corrections` (Line 92-136)
   - Route function for generating correction prompts.
   - Decorated with `token_required`.
   - Retrieves corrections and result data from the JSON request.
   - Validates input data and ensures required attributes are present.
   - Calls the `generate_correction_prompt` function.
   - Returns the generated prompt as a JSON response.

5. `if __name__ == '__main__'` (Line 139-141)
   - Entry point for running the Flask app locally.
   - Initiates the Flask app with debugging enabled.


***


##  [document_content_extractor.py](https://github.com/atbasu/document-content-extractor/blob/master/document_content_extractor.py)

### Code Summary

The `document_content_extractor.py` section of the code provides functions for uploading, processing, and analyzing documents using OpenAI's APIs. It handles tasks such as processing documents, generating metrics, identifying corrections, and outputting results.

### Function Descriptions

1. `upload_and_process_document` (Line 23-59)
   - Uploads and processes a document using OpenAI's APIs.
   - Reads document content and extracts information asynchronously.
   - Returns the processing result with additional data.

2. `write_metrics` (Line 62-90)
   - Writes processing metrics to a CSV file.
   - Creates a CSV file with data about the document processing.
   - Returns the name of the created CSV file.

3. `generate_correction_prompt` (Line 93-121)
   - Generates a correction prompt based on incorrect extractions.
   - Creates a prompt to ask how wrongly extracted fields can be corrected.

4. `check_for_errors` (Line 124-211)
   - Checks for incorrect values extracted from the document.
   - Asks the user to verify if values are incorrect and collect corrections.
   - Returns corrections and a correction prompt if needed.

5. `get_parser_result` (Line 214-256)
   - Retrieves parser results and logs.
   - Sets up logging and parses document content using APIs.
   - Returns the result and a logger.

6. `run_app` (Line 259-277)
   - Executes the application to process a document.
   - Utilizes various functions to process and output results.

7. `main` (Line 280-448)
   - Entry point for running the document processing application.
   - Reads environment variables and user inputs.
   - Processes document, generates metrics, identifies corrections, and outputs results.

8. `if __name__ == '__main__'` (Line 451-453)
   - Entry point for running the `main` function if the script is executed directly.


***


##  [content_extractor.py](https://github.com/atbasu/document-content-extractor/blob/master/content_extractor.py)

## Code Summary

The `content_extractor.py` section of the code provides functions for processing prompts, querying OpenAI's APIs, and extracting key-value pairs from responses. It also handles cleaning prompts, tokenizing text, and generating usage statistics.

## Function Descriptions

1. `clean_prompt` ([Line 13](https://github.com/atbasu/document-content-extractor/blob/800a1b61973a602b43d1f706ed8c08138ad5f88e/content_extractor.py#L13)-37)
   - Cleans a prompt by tokenizing and removing stop words.
   - Adjusts the prompt to fit within a specified token limit.

2. `get_prompts` ([Line 40](https://github.com/atbasu/document-content-extractor/blob/800a1b61973a602b43d1f706ed8c08138ad5f88e/content_extractor.py#L40)-77)
   - Generates prompts from a given text based on parser configuration.
   - Cleans the prompt and divides it into multiple prompts based on split configurations.

3. `OpenAIException` ([Line 80](https://github.com/atbasu/document-content-extractor/blob/800a1b61973a602b43d1f706ed8c08138ad5f88e/content_extractor.py#L80)-84)
   - Custom exception class for handling OpenAI API exceptions.

4. `process_chunk` ([Line 87](https://github.com/atbasu/document-content-extractor/blob/800a1b61973a602b43d1f706ed8c08138ad5f88e/content_extractor.py#L87)-163)
   - Asynchronously queries the OpenAI API with a prompt.
   - Handles retries and error handling for API requests.

5. `process_prompts` ([Line 166](https://github.com/atbasu/document-content-extractor/blob/800a1b61973a602b43d1f706ed8c08138ad5f88e/content_extractor.py#L166)-188)
   - Asynchronously processes a list of prompts using `process_chunk`.
   - Gathers responses and cleaned text for each prompt.

6. `extract_values` ([Line 191](https://github.com/atbasu/document-content-extractor/blob/800a1b61973a602b43d1f706ed8c08138ad5f88e/content_extractor.py#L191)-204)
   - Extracts key-value pairs from text responses.
   - Parses lines in the format "[key]: [value]" and creates a dictionary.

7. `process_results` ([Line 207](https://github.com/atbasu/document-content-extractor/blob/800a1b61973a602b43d1f706ed8c08138ad5f88e/content_extractor.py#L207)-230)
   - Processes responses and generates usage statistics.
   - Extracts key-value pairs from responses and counts token usage.

8. `extract_content_async` ([Line 233](https://github.com/atbasu/document-content-extractor/blob/800a1b61973a602b43d1f706ed8c08138ad5f88e/content_extractor.py#L233)-287)
   - Asynchronously processes prompts and responses.
   - Generates cleaned text, result data, and usage statistics.

***


##  [content_extractor.py](https://github.com/atbasu/document-content-extractor/blob/master/content_extractor.py)

### Code Summary

The `utils.py` section of the code contains utility functions used for various purposes, including logging setup, reading user-provided arguments, reading document contents, and handling JSON serialization.

### Function Descriptions

1. `get_formatted_prompt_fields` (Line 11-15)
   - Formats prompt fields based on filter conditions.
   - Returns formatted field descriptions.

2. `format_prompt` (Line 17-22)
   - Formats a prompt with fields, cleaned text, and prefixes/suffixes.
   - Creates a complete prompt string.

3. `setup_logging` (Line 24-67)
   - Sets up logging for the application.
   - Creates a logger, file handler, and formatter.

4. `read_document_PYPDF2` (Line 69-78)
   - Reads text from a PDF document using PyPDF2 library.

5. `read_document` (Line 80-84)
   - Reads text from a document using pdfminer.high_level.

6. `clear_screen` (Line 86-88)
   - Clears the terminal screen.

7. `read_args` (Line 90-118)
   - Reads user-provided arguments using argparse.
   - Returns arguments and sets the log level.

8. `read_env_vars` (Line 120-146)
   - Reads environment variables from `config.ini`.
   - Returns variables specified in the `variables` parameter.

9. `CustomEncoder` (Line 148-153)
   - Custom JSON encoder to handle non-serializable objects.

10. `write_result_to_json` (Line 155-172)
    - Writes a dictionary to a JSON file.
    - Creates the directory if it doesn't exist.

11. `read_stopwords` (Line 174-178)
    - Reads stop words from a file.
    - Returns a set of stop words.

***


##  [document_reader.py](https://github.com/atbasu/document-content-extractor/blob/master/document_reader.py)

### Code Summary

The `document_reader.py` section provides a function to read the content of different types of documents, including PDFs, plain text files, DOCX files, and email messages.

### Functions and Descriptions

#### Function: `read_document(file_path)` (Line 7-31)

This function reads the content of a given document file.

1. Open the specified file in binary read mode (`'rb'`).
2. Determine the file type based on the extension:
   - If it's a PDF file, use the `fitz` library to open and read text from each page.
   - If it's a TXT file, decode the binary content to UTF-8 and return it as text.
   - If it's a DOCX file, use the `docx` library to extract text from each paragraph.
   - If it's an EML file (email message), use the `email` library to extract plain text content from email parts.
3. Return the extracted text content.


***


##  [config.ini](https://github.com/atbasu/document-content-extractor/blob/master/config.ini)

### Configuration Summary

The `config.ini` file contains configuration settings used by the application. It defines sections for OpenAI API configuration, extractor settings, and prompt engineering.

### Sections and Function Descriptions

#### Section: `[openai]` (Line 1-5)

1. `api_key`: Your OpenAI API key.
2. `model`: The OpenAI model to be used (e.g., "text-davinci-003").
3. `retry_delay`: Time in seconds to wait before retrying a failed request.
4. `max_retries`: Maximum number of retries for a failed request.

#### Section: `[extractor]` (Line 7-12)

1. `file_folder`: Folder containing the sample forms to be processed.
2. `results_folder`: Folder where run results will be stored.
3. `metrics_folder`: Folder where run metrics will be stored.
4. `parser_config`: Path to the JSON file containing the parser configuration.

#### Section: `[prompt_eng]` (Line 14-21)

1. `prefix`: Prefix text for the prompt.
2. `midfix`: Midfix text for the prompt.
3. `suffix`: Suffix text for the prompt.
4. `max_chunk`: Maximum number of characters in a prompt chunk.
5. `splits`: Number of splits to divide the prompt into.
6. `max_tokens`: Maximum tokens allowed in a prompt.
7. `response_tokens`: Maximum tokens for response from the OpenAI API.
8. `prompt_threshold`: Threshold for prompt truncation.
9. `stopwords`: Path to the file containing stopwords.


***



## [closewise_parser_configurator.json](https://github.com/atbasu/document-content-extractor/blob/master/closewise_parser_configurator.json)

The `closewise_parser_configurator.json` file is a sample JSON configuration with various fields and their descriptions. This file defines the structure and attributes of fields that need to be extracted from closing confirmation text. This configuration is crucial for specifying what information the content extraction process should target.

- Usage: This JSON configuration is used primarily in the content extraction process to format prompts and guide the extraction of specific field values. It provides a clear structure for extracting key details from closing confirmation text.

### `content_extractor.py`

The `content_extractor.py` file contains the core logic for processing prompts, querying the OpenAI API, and extracting content based on the defined configurations.

- File: [`content_extractor.py`](https://github.com/atbasu/document-content-extractor/blob/master/content_extractor.py)
- Usage: Within the `get_prompts` function, the fields specified in `closewise_parser_configurator.json` are used to determine which information needs to be extracted. The `format_prompt` function utilizes this configuration to construct prompts for field extraction. Subsequent processing within the `process_results` function also relies on this configuration to identify and organize extracted key-value pairs.

### `config.ini`

The `config.ini` file contains various configurations used throughout the content extraction process.

- File: [`config.ini`](https://github.com/atbasu/document-content-extractor/blob/master/config.ini)
- Usage: The path to the `closewise_parser_configurator.json` file is defined in the `parser_config` field of the `extractor` section. This allows the content extraction process to access the JSON configuration and use it for formatting prompts and guiding field extraction.

By defining and maintaining the `closewise_parser_configurator.json` configuration file, the content extraction process can systematically extract essential details from closing confirmation text based on the specified field attributes.

Overall, this JSON configuration file provides a structured way to define and extract various data points from closing confirmation text, making the content extraction process more organized and customizable.
