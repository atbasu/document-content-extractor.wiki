## Table of Contents

- [Application Workflow](#application-workflow)
  - [Step 1: Configuration Setup](#step-1-configuration-setup)
  - [Step 2: Document Reading](#step-2-document-reading)
  - [Step 3: Clean and Format Prompt](#step-3-clean-and-format-prompt)
  - [Step 4: Asynchronous Extraction](#step-4-asynchronous-extraction)
  - [Step 5: Results Processing](#step-5-results-processing)
  - [Step 6: Output and Logging](#step-6-output-and-logging)
  - [Step 7: Error Handling](#step-7-error-handling)
- [Frequently asked questions](#frequently-asked-questions)
  - [How is the prompt divided into chunks to handle parallel processing?](#how-is-the-prompt-divided-into-chunks-to-handle-parallel-processing)
  - [How can user feedback on extractions in one run used to improve extractions in future runs?](#how-can-user-feedback-on-extractions-in-one-run-used-to-improve-extractions-in-future-runs)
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

## Frequently asked questions

### How is the prompt divided into chunks to handle parallel processing?

The prompt is converted into chunks using the following steps within the [get_prompts](https://github.com/atbasu/document-content-extractor/wiki/Code-Walkthrough#function-descriptions-2) function:

1. Calculate the number of fields to be processed. This is determined by the length of the fields list, which is obtained by calling the get_formatted_prompt_fields function with the config and the is_required function as arguments.

2. Determine the number of splits based on the splits variable, which is obtained from the env_vars dictionary. The splits variable specifies how many chunks the prompt should be split into.

3. Calculate the chunk_size by dividing the total number of fields by the number of splits. The math.ceil function is used to ensure that the chunks are evenly distributed, rounding up to the nearest integer if needed.

4. Once the chunk_size is determined, the original prompt text is divided into multiple prompts. This is done by iterating over a range from 0 to splits - 1.

5. For each iteration, a new prompt is generated using the format_prompt function. This function takes various components, including the prefix, a subset of fields based on the current chunk, midfix, the cleaned_text, and suffix. These components are combined to create a new prompt.

6. The resulting prompts are collected in a list, and this list of prompts is returned from the get_prompts function.

In summary, the get_prompts function divides the original prompt into multiple smaller prompts by splitting the fields based on the specified number of splits. Each chunk of fields is used to generate a new prompt, resulting in a list of prompts that can be used for further processing.

### How can user feedback on extractions in one run used to improve extractions in future runs?

the function check_for_errors allows the user to provide feedback on incorrect extractions from a prompt. This feedback can be used to improve extractions in future runs as follows:

1. User Identification of Incorrect Values:
 - The user is prompted to identify if any of the extracted values are incorrect by answering "y" or "n."
 - If the user identifies incorrect values ("y"), they are asked to specify which fields contain incorrect values.

2. Correction Input:

 - For each identified field with incorrect values, the user is prompted to provide:
    1. The correct value for the field.
    2. A justification or explanation for the correction.

3. Corrections Dictionary:

 - The corrections made by the user are collected in a corrections dictionary, where each entry contains:
    - The field name.
    - The corrected value.
    - The justification for the correction.

4. Use of Corrections for Future Runs:

 - The corrections dictionary can be used to refine and improve the prompt for future runs.
 - Specifically, the corrections can be applied to modify the prompt by updating the values or conditions that led to incorrect extractions.

5. Generation of Correction Prompt:

 - The function generate_correction_prompt is used to construct a correction prompt.
 - This prompt includes the original prompt, highlighting the fields with incorrect extractions and providing the correct values and justifications.
 - The correction prompt solicits suggestions from the user on how to modify the original prompt to improve extractions.
 - Check out the [Example of Correction Prompt with Response](https://github.com/atbasu/document-content-extractor/wiki/Example-of-Correction-Prompt-with-Response) for more details

6. Incorporating User Suggestions:

 - Based on the user's feedback and the generated correction prompt, the user can suggest modifications to the original prompt.
 - These modifications may involve rephrasing or restructuring the prompt to make it clearer or more specific, addressing the issues that led to incorrect extractions.

In summary, user feedback on incorrect extractions in one run is used to identify problematic areas in the prompt and provide corrections. These corrections, along with the user's input on how to modify the prompt, can be used to iteratively refine and improve the prompt for future runs, thereby enhancing the accuracy of extractions.


## Summary

The document content extraction application seamlessly automates the process of extracting specific information from various document types. It employs a structured configuration setup, efficient document reading methods, prompt formatting, asynchronous API queries, and robust error handling. By leveraging the OpenAI API and well-defined field configurations, the application extracts accurate key details from closing confirmation text, ultimately enhancing efficiency and accuracy in the extraction process.
