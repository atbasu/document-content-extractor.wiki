## Table of Contents

1. [How is the prompt divided into chunks to handle parallel processing?](#how-is-the-prompt-divided-into-chunks-to-handle-parallel-processing)
2. [How does the application process each chunk of the prompt and then generate the final output in required format?](how-does-the-application-process-each-chunk-of-the-prompt-and-then-generate-the-final-output-in-required-format)
3. [How can user feedback on extractions in one run used to improve extractions in future runs?](#how-can-user-feedback-on-extractions-in-one-run-used-to-improve-extractions-in-future-runs)


***


## How is the prompt divided into chunks to handle parallel processing?

The prompt is converted into chunks using the following steps within the [get_prompts](https://github.com/atbasu/document-content-extractor/wiki/Code-Walkthrough#function-descriptions-2) function:

1. Calculate the number of fields to be processed. This is determined by the length of the fields list, which is obtained by calling the `get_formatted_prompt_fields` function with the config and the is_required function as arguments.

2. Determine the number of splits based on the splits variable, which is obtained from the `env_vars` dictionary. The splits variable specifies how many chunks the prompt should be split into.

3. Calculate the `chunk_size` by dividing the total number of fields by the number of splits. The math.ceil function is used to ensure that the chunks are evenly distributed, rounding up to the nearest integer if needed.

4. Once the `chunk_size` is determined, the original prompt text is divided into multiple prompts. This is done by iterating over a range from 0 to splits - 1.

5. For each iteration, a new prompt is generated using the `format_prompt` function. This function takes various components, including the `prefix`, a subset of fields based on the current chunk, `midfix`, the `cleaned_text`, and `suffix`. These components are combined to create a new prompt.

6. The resulting prompts are collected in a list, and this list of prompts is returned from the `get_prompts` function.

In summary, the `get_prompts` function divides the original prompt into multiple smaller prompts by splitting the fields based on the specified number of splits. Each chunk of fields is used to generate a new prompt, resulting in a list of prompts that can be used for further processing.

## How does the application process each chunk of the prompt and then generate the final output in required format?

The application processes each chunk of the prompt and generates the final output in the required format through the following steps, primarily involving the functions [process_prompts, process_chunk, process_results, and extract_values](https://github.com/atbasu/document-content-extractor/wiki/Code-Walkthrough#function-descriptions-2):

- `process_prompts` Function:

  The `process_prompts` function is called with the event and `env_vars` as parameters. This function is responsible for querying multiple prompts asynchronously.

- Async Querying of Prompts:

  Inside the `process_prompts` function, a list of prompts to be queried is obtained using the `get_prompts` function. These prompts are divided into chunks, and the `cleaned_text` variable is also obtained.

- Asynchronous Processing of Prompts:

  - The code asynchronously processes each prompt chunk by calling the `process_chunk` function in parallel using asyncio. Each prompt is passed as a parameter to `process_chunk`.
  - The function parameters include model information, API key, and other retry-related configurations.

- `process_chunk` Function:

  - The `process_chunk` function is responsible for sending a single prompt to the OpenAI API for completion. It handles retries, error handling, and response retrieval.
  - It sends an HTTP POST request to the OpenAI API, including the prompt, model, API key, and other parameters.
  - If the API response is successful (status code 200), the JSON response is returned as the result.
  - If the API returns a 500 status code (indicating a server error), it retries up to the specified number of times with a delay.
  - It also handles other potential error scenarios (e.g., 401 for authentication, 429 for rate limiting).

- Collecting Prompt Results:

  In the `process_prompts` function, the results from all the asynchronous queries are collected into the responses list.

- `process_results` Function:

  - After obtaining responses for all prompts, the process_results function processes these responses.
  - It logs each prompt and its corresponding response.
  - It uses the `extract_values` function to extract key-value pairs from the response text in the format [field]: [value].
    - Input Text Splitting: The function takes a text input and splits it into individual lines using the newline character ('\n') as a delimiter. This step separates the text into distinct lines, assuming that each line contains a key-value pair in the format "[Key]: [Value]."
    - Iterating Over Lines: The function iterates over each line obtained from the text split.
    - Key-Value Pair Detection: For each line, it checks if there is a colon (':') present. The colon is used as a delimiter between the key and the corresponding value in the expected format.
    - Extraction of Key and Value: If a colon is found in the line, the function splits the line into two parts: the key and the value. It uses the split method with a limit of 1 (split(':', 1)) to ensure that only the first colon is used as the delimiter. This avoids issues if the value contains additional colons.
    - Cleaning Key and Value: After splitting, any leading or trailing whitespace is removed from both the key and the value using the strip method. This ensures that extraneous spaces do not affect the extracted data.
    - Storing Key-Value Pair: The key-value pair is then added to a dictionary called data_dict, where the key is the cleaned key, and the value is the cleaned value. This process continues for each line in the input text.
    - Completion of Extraction: Once all lines have been processed, the function returns the data_dict containing all the extracted key-value pairs.

- Output Formatting:

  - The extracted key-value pairs are stored in the `output_dict`.
  - The usage statistics for each prompt response are collected and aggregated into the `usage_dict`.

- Final Output:

  The final output consists of two parts:
  1. `output_dict`: Contains key-value pairs extracted from all prompts.
  2. `usage_dict`: Contains aggregated usage statistics from all prompts.


In summary, the application processes each chunk of the prompt asynchronously, sends it to the OpenAI API, collects and logs the responses, extracts key-value pairs, and aggregates usage statistics. The final output is presented in the required format, making use of dictionaries (output_dict and usage_dict) to store the relevant data.

## How can user feedback on extractions in one run used to improve extractions in future runs?

The function [check_for_errors](https://github.com/atbasu/document-content-extractor/wiki/Code-Walkthrough#document_content_extractorpy) allows the user to provide feedback on incorrect extractions from a prompt. This feedback can be used to improve extractions in future runs as follows:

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

   - The function `generate_correction_prompt` is used to construct a correction prompt.
   - This prompt includes the original prompt, highlighting the fields with incorrect extractions and providing the correct values and justifications.
   - The correction prompt solicits suggestions from the user on how to modify the original prompt to improve extractions.
   - Check out the [Example of Correction Prompt with Response](https://github.com/atbasu/document-content-extractor/wiki/Example-of-Correction-Prompt-with-Response) for more details

6. Incorporating User Suggestions:

   - Based on the user's feedback and the generated correction prompt, the user can suggest modifications to the original prompt.
   - These modifications may involve rephrasing or restructuring the prompt to make it clearer or more specific, addressing the issues that led to incorrect extractions.

In summary, user feedback on incorrect extractions in one run is used to identify problematic areas in the prompt and provide corrections. These corrections, along with the user's input on how to modify the prompt, can be used to iteratively refine and improve the prompt for future runs, thereby enhancing the accuracy of extractions.