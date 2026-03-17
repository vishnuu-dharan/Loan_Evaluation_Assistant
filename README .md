# Loan Evaluation Assistant

This project is a Google Colab notebook for regulatory-aligned loan application analysis. It extracts structured data from loan documents, uses an FDIC policy JSON as the source of truth, and answers loan-related questions through a Gradio interface.

## Project File

- `Loan_Evaluation_Assistant.ipynb`

## Features

- Extracts relevant loan application data from uploaded images
- Grounds responses in the FDIC policy content included in the notebook
- Answers loan-review questions in a policy-focused format
- Includes a Gradio UI for document upload and chat

## Requirements

- Google Colab
- Nexus/OpenAI-compatible API access
- Colab secrets for:
  - `API_KEY`
  - `BASE_URL`

## How To Run

1. Open `Loan_Evaluation_Assistant.ipynb` in Google Colab.
2. Add `API_KEY` and `BASE_URL` in Colab Secrets.
3. Run the notebook cells in order.
4. Upload or update the loan document image paths used in the extraction section.
5. Run the Gradio cells to launch the interface.

## Models Used

- `gemini-2.5-flash` for document extraction
- `gpt-4.1-nano` for policy-grounded responses
