# Resume AI – Personal AI Representative

An AI-powered chatbot that represents me professionally by answering questions about my background, skills, projects, and experience.

The chatbot uses my resume, LinkedIn profile, and personal summary as context to respond as if a recruiter, employer, or collaborator were speaking directly with me.

## Features

* AI-powered personal representative
* Answers questions about skills, projects, and experience
* Uses OpenAI function calling
* Collects contact information from interested recruiters
* Records unknown questions for future improvement
* Deployed with Gradio and Hugging Face Spaces


## Tech Stack

* Python
* OpenAI API
* Gradio
* Hugging Face Spaces
* PyPDF
* dotenv
* Requests

## How It Works

1. Load personal profile data from:

   * LinkedIn PDF
   * Personal summary

2. Build a system prompt containing:

   * Background
   * Skills
   * Experience

3. User asks a question.

4. OpenAI generates a response while staying in character.

5. Function calling enables:

   * Recording recruiter contact details
   * Recording unanswered questions

## Project Structure

resume-ai/
├── app.py
├── requirements.txt
├── .env
├── me/
│   ├── linkedin.pdf
│   └── summary.txt
└── README.md

## Installation

Clone the repository:

```bash
git clone <repo-url>
cd resume-ai
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a .env file:

```env
OPENAI_API_KEY=your_api_key
PUSHOVER_TOKEN=your_token
PUSHOVER_USER=your_user
```

Run locally:

```bash
python app.py
```

## Environment Variables

| Variable       | Description        |
| -------------- | ------------------ |
| OPENAI_API_KEY | OpenAI API Key     |
| PUSHOVER_TOKEN | Pushover App Token |
| PUSHOVER_USER  | Pushover User Key  |

## Future Improvements

* Resume upload support
* ATS score generation
* Job description matching
* Resume optimization suggestions
* Multi-language support
* Voice interaction

## Author

Indira Verma

Backend Development | Cloud Computing | AI

Feel free to connect and collaborate.
