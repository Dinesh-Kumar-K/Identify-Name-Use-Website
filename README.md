# Company Official Name Extractor

This notebook outlines a process to extract official company names from a list of website URLs using the Gemini AI model.

---

## Setup and Imports

First, we import all the necessary libraries for web scraping, data manipulation, and asynchronous processing.

```python
import requests
from bs4 import BeautifulSoup
import json
from concurrent.futures import ThreadPoolExecutor
import pandas as pd
import re
from tqdm import tqdm
import time
import urllib
tqdm.pandas()
```

---

## Gemini API Interaction Setup

Here, we define the `headers` and `params` required to interact with the Gemini API. These are crucial for making authenticated and correctly formatted requests. The `headers` include details about the browser and acceptable content types, while `params` specify the model and other operational parameters.

```python
headers = {
    'accept': '*/*',
    'accept-language': 'en-US,en;q=0.9,en-IN;q=0.8,ta;q=0.7',
    'content-type': 'application/x-www-form-urlencoded;charset=UTF-8',
    'origin': 'https://gemini.google.com',
    'priority': 'u=1, i',
    'referer': 'https://gemini.google.com/',
    'sec-ch-ua': '"Chromium";v="136", "Microsoft Edge";v="136", "Not.A/Brand";v="99"',
    'sec-ch-ua-arch': '"x86"',
    'sec-ch-ua-bitness': '"64"',
    'sec-ch-ua-form-factors': '"Desktop"',
    'sec-ch-ua-full-version': '"136.0.3240.92"',
    'sec-ch-ua-full-version-list': '"Chromium";v="136.0.7103.113", "Microsoft Edge";v="136.0.3240.92", "Not.A/Brand";v="99.0.0.0"',
    'sec-ch-ua-mobile': '?0',
    'sec-ch-ua-model': '""',
    'sec-ch-ua-platform': '"Windows"',
    'sec-ch-ua-platform-version': '"19.0.0"',
    'sec-ch-ua-wow64': '?0',
    'sec-fetch-dest': 'empty',
    'sec-fetch-mode': 'cors',
    'sec-fetch-site': 'same-origin',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/136.0.0.0 Safari/537.36 Edg/136.0.0.0',
    'x-goog-ext-525001261-jspb': '[1,null,null,null,"9ec249fc9ad08861"]',
    'x-same-domain': '1',
    # Note: Cookies are sensitive and should be managed securely.
    # 'cookie': '_ga=GA1.1.2100442699.1732511904; ... (your actual cookies here)',
}

params = {
    'bl': 'boq_assistant-bard-web-server_20250521.08_p3',
    'f.sid': '-864817863245839544',
    'hl': 'en',
    '_reqid': '13034202',
    'rt': 'c',
}

# The 'cookies' variable would need to be defined here with your actual cookies.
# For security, it's recommended to load cookies from a secure source or environment variable.
# Example:
# cookies = {
#     '_ga': 'GA1.1.2100442699.1732511904',
#     # ... other cookies
# }
# For demonstration purposes, we'll assume 'cookies' is defined elsewhere.
```

---

## Function to Interact with Gemini AI

This function `RealTimeGminiAIModel` takes a website URL as input and sends a request to the Gemini API to extract the company name. The prompt is carefully constructed to ask Gemini to return the company name in JSON format.

```python
def RealTimeGminiAIModel(website):
      # Constructing the data payload for the POST request.
      # The 'f.req' parameter contains the prompt and other instructions for Gemini.
      data = f'f.req=%5Bnull%2C%22%5B%5B%5C%22Extract%20company%20name%20from%20provided%20website%20and%20return%20JSON%20format%20%20%5C%5Cn%20%20{website}%5C%22%2C0%2Cnull%2Cnull%2Cnull%2Cnull%2C0%5D%2C%5B%5C%22en%5C%22%5D%2C%5B%5C%22c_feaaa78625c2325f%5C%22%2C%5C%22r_5f95feb8ceef9e0d%5C%22%2C%5C%22rc_b699e05bd28b4221%5C%22%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2C%5C%22%5C%22%5D%2C%5C%22!REelRx_NAAb6l4bd2pdCfbEcpgYL4o07ADQBEArZ1BhFCvDY8_82EVzpamYtWSzPBF5fUtuQ-8sTt7EAlWZwBOcgJsJB01azVwZDzwjwAgAAAY5SAAAAPGgBB34AP9Es2SoktPUdOgnoMRqg1GXoEJACiuf_9JOtpFtLm6KxiKC6tWXKmX-jk9Ht7uiP7jdnQ143oD9yiEh1cHhJypkDfe5JGUoS6ECh1rQVnsQmSpO9nMmdqgUT9zEfQpixHFsVGI8xh59Efd_zcV1JaLf6tnhMWH_-FVgbf34tX7m1Claua3mIpUiK1bFbL3-Pg6YZZ4EnHydK-JRDX8y6B588eP-GPI0YubquxjJgcX-pn49z3PHFnQGPyrR7EFN61Mu33fkd1tBfH2SDZfFkWmdHHReZs7n5mVHgAOzCrv6FBJjYqVS0KRVBM2S5GG9tX6Sz0Svk7R0dR39fQtlUZ1R7J3q-YZCi9SCoIgKaLmxCtW0ISZj5UyP7u0_u5_MPrKjiJUosirJDDftRmGuYMWRHdiJlQSstR_Ao6aEI9vXj0UMg9Lgb3yYzibmbwSV1L4VLpOqR7INmqE6o9KqEqfnoKatquVJtLY--KUvzFRNEAw_08VS_3ZcGhY7sQo8GsQHNh-H626EzG01w2x2iKe8cesfBAZCvvLrRdl7au5tiaK91ehFvdWnip-GMBId2lGahuSMNe15K-1tD2IasqP2wnMxK1BdJa9l9GIgLwRhTEkGbjk4sg1XFzgah9PGop97q4rbXmK_gjbfltXItstv7GnaIZRG35-4rdqEyYQHkk-LHq3wrUHreLMaZJMAhE_MbStJ7Nb_gEG2PsmALS47P8C3tOlXX9X0T2tfNMC1pXrrEHxKMTR5s3HSzAX4EEBn50pKL8hjK-P2Mub30oyl0lcDPndw2atmRKnk0bPvo7BimR9B7-Izp3di59uRts8fd8KKBJX6FfZboAEKVcITcu-dVnT60yYqxreY4JqbEmCtYgqtoDeQYIWPZpVCNW0bk7b-mQ0ynBbjfrRhDv8Idam-nWwSP6iOCfKazvymTB2Mx1b6xtbMH1KAHyBbuE5rcl_oSfQ-JJaR2OsU-9pwNBS0ncpm_aZbVo93q-I15WKuEBtIx7ZYduENnakLDaWwFPy4mZunYelZuBspRkbtjChuV26RCV1grLqIe1Cct4Ow_qGetfimVuEJQ32LbqMufpae3LyXLnTXoEWiikVqEk5LWhNodh-0U111H0YiF0OMUbXJnY9rpHeAfMPPXOehpdsocjc0hXB22hmB5kNOgBdsDfN8dI3rOOBO-g_ZrOK5Bb3QAYGvTHlMDBvcvK9BLL2ij-12bNA3Lv-NWcjikMJn58OiD1HApgOXPjvPut1fRaXA2wNpzJvZniYVD%5C%22%2C%5C%229bfe521028764c073674cadf571c60d4%5C%22%2Cnull%2C%5B0%5D%2C1%2Cnull%2Cnull%2C1%2C0%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5B10%5D%5D%2C0%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2C1%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B1%2C2%2C3%2C4%2C5%2C6%2C7%2C8%2C9%2C10%2C11%2C12%2C13%2C14%2C15%2C16%2C17%2C18%2C19%2C20%5D%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B1%5D%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5D%5D%22%5D&at=AJoiUyMmaB1QIAykutK3Lz530O0r%3A1748318351327&'

      response = requests.post(
          'https://gemini.google.com/_/BardChatUi/data/assistant.lamda.BardFrontendService/StreamGenerate',
          params=params,
          cookies=cookies, # Ensure 'cookies' is defined and contains valid cookies
          headers=headers,
          data=data,
      )

      return response.text
```

---

## JSON Extraction Helper Function

This function `extract_json_objects` is designed to parse the raw text response from Gemini and attempt to extract a JSON object. It uses a regular expression to find content within curly braces and returns the first valid JSON-like string found. If no match is found, it returns a default dictionary.

```python
def extract_json_objects(text):
    # Regular expression to match JSON-like objects or arrays.
    # This pattern looks for content enclosed in curly braces {}.
    pattern = r'\{.*?\}'

    # Cleaning the text by removing specific escape characters.
    str_clean = text.replace('\\n','').replace('\\','').replace('','')

    # Find all occurrences of the pattern in the cleaned text.
    matches = re.findall(pattern, str_clean)

    try:
        # Attempt to return the first extracted JSON object.
        return matches[0]
    except IndexError:
        # If no matches are found, return a default dictionary with a None value.
        return {'copyright_name': None}
```

---

## Initial JSON Extraction Test

This cell demonstrates calling the `extract_json_objects` function with a sample `response.text`. This is useful for testing the extraction logic before processing a large dataset.

```python
# Assuming 'response' is a variable holding the result from RealTimeGminiAIModel.
# For example:
# response = RealTimeGminiAIModel("example.com")
# extract_json_objects(response.text)
```

---

## Data Loading

We load the input data containing website URLs from an Excel file named `website url.xlsx`. This file should have a column named 'Domain URL'.

```python
input_df = pd.read_excel('/content/website url.xlsx')
```

---

## Processing Websites and Fetching Gemini Results

This loop iterates through each 'Domain URL' in the `input_df`, calls `RealTimeGminiAIModel` to get the Gemini API response for each website, and stores these results in a list. The `tqdm` library is used to display a progress bar.

```python
results = []
for i in tqdm(input_df['Domain URL']):
    result = RealTimeGminiAIModel(i)
    results.append(result)
```

---

## Adding Gemini Results to DataFrame

The collected Gemini API responses are added as a new column named `GeminiResult` to the `input_df` DataFrame.

```python
input_df['GeminiResult'] = results
```

---

## Extracting Structured JSON from Gemini Results

We apply the `extract_json_objects` function to the `GeminiResult` column to parse the JSON-like output from Gemini. The structured JSON results are stored in a new column called `VGeminiResult`.

```python
input_df['VGeminiResult'] = input_df['GeminiResult'].apply(extract_json_objects)
```

---

## JSON Loader Function (Currently Not Used)

This function `json_loder` is defined to load a JSON string into a Python dictionary. However, it's not currently used in the provided workflow.

```python
def json_loder(text):
    json_text = json.loads(text)
    # The function body is incomplete as it doesn't return or use json_text.
    # Example usage would be: return json.loads(text)
```

---

## Saving Results (Commented Out)

The following line is commented out but shows how you would save the DataFrame with the extracted company names to a new Excel file named `company name extrcted from website.xlsx`.

```python
# input_df.to_excel('company name extrcted from website.xlsx')
```