## Table of Contents

- [Application Workflow](#application-workflow)
  - [Step 1: Configuration Setup](#step-1-configuration-setup)
  - [Step 2: Document Reading](#step-2-document-reading)
  - [Step 3: Clean and Format Prompt](#step-3-clean-and-format-prompt)
  - [Step 4: Asynchronous Extraction](#step-4-asynchronous-extraction)
  - [Step 5: Results Processing](#step-5-results-processing)
  - [Step 6: Output and Logging](#step-6-output-and-logging)
  - [Step 7: Error Handling](#step-7-error-handling)
- [Summary](#summary)


***


## Application Workflow

The document content extraction application is designed to automate the process of extracting specific information from closing confirmation text using the OpenAI API. The application follows a series of steps to achieve this. 

<img width="1050" alt="Architecture Diagram" src="https://github.com/atbasu/document-content-extractor/assets/21064558/92e1109f-1294-4c21-ae8c-ef8896f10469">


### Step 1: Configuration Setup

1. The application loads configuration values from the `config.ini` file, including OpenAI API credentials, model settings, prompt configurations, and other environment variables.
2. Additionally, the application accesses the `closewise_parser_configurator.json` file, which defines the structure of fields to be extracted from closing confirmation text.

### Step 2: Document Reading

1. The application takes the path to a document as input.
2. It reads the content of the document based on its file type (PDF, TXT, DOCX, EML).
3. For PDF documents, PyMuPDF's `fitz` library is used to extract text from each page.
4. For TXT documents, the content is directly decoded from bytes.
5. For DOCX documents, the `python-docx` library extracts text from each paragraph.
6. For EML files (email messages), the application extracts plain text content from email parts.

### Step 3: Clean and Format Prompt

1. The extracted content is cleaned to remove irrelevant information.
2. Fields defined in `closewise_parser_configurator.json` are formatted into a structured prompt.
3. The cleaned text is integrated into the formatted prompt, creating a full prompt for extraction.

### Step 4: Asynchronous Extraction

1. The application divides the formatted prompt into chunks based on configuration.
2. Asynchronous requests are initiated to query the OpenAI API with each chunked prompt.
3. The OpenAI API generates responses based on the provided prompt.
4. Retries are performed in case of API errors (e.g., rate limits, server errors).

### Step 5: Results Processing

1. Extracted content from OpenAI API responses is parsed to obtain key-value pairs.
2. Usage statistics are collected to monitor API consumption.
3. The extracted key-value pairs and usage statistics are returned as results.
4. The results are also logged for reference and debugging purposes.

### Step 6: Output and Logging

1. Extracted content, cleaned text, and usage statistics are organized.
2. Results are written to a JSON file named based on run information.
3. Logging data is captured, including API requests, responses, and errors.
4. A log file is generated, providing a detailed record of the extraction process.

### Step 7: Error Handling

1. OpenAI API exceptions and unexpected errors are caught.
2. Error messages and exception details are logged and returned.
3. The application gracefully handles errors to ensure proper execution.


## Summary

The document content extraction application seamlessly automates the process of extracting specific information from various document types. It employs a structured configuration setup, efficient document reading methods, prompt formatting, asynchronous API queries, and robust error handling. By leveraging the OpenAI API and well-defined field configurations, the application extracts accurate key details from closing confirmation text, ultimately enhancing efficiency and accuracy in the extraction process. For further clarifications please refer to the [FAQ ](https://github.com/atbasu/document-content-extractor/wiki/Frequently-Asked-Questions) included in the wiki.
