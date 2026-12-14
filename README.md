# AI Chemist

A Streamlit web app that identifies pharmaceutical tablets from a photo. You upload an image and the app sends it to Google Gemini (`gemini-1.5-flash`), which returns a structured description of each tablet it recognizes: name, purpose, key features, common uses and specifications.

**Live demo:** https://chemist-ai.streamlit.app/

> This is an educational project. Its output is not medical advice. Always check medicines with a pharmacist or doctor.

## How it works

1. The user uploads a JPG, JPEG or PNG image and can type an optional prompt.
2. `input_image_setup()` reads the uploaded bytes and MIME type into the format the Gemini SDK expects.
3. `get_gemini_response()` sends the prompt and image to `gemini-1.5-flash` through the `google-generativeai` SDK.
4. The response is rendered in the page. Errors such as a missing file or an API failure are shown with `st.error`.

## Tech stack

Python, Streamlit, Google Generative AI (Gemini 1.5 Flash), Pillow, python-dotenv

## Project structure

| Path | Purpose |
| :--- | :--- |
| `app.py` | Streamlit app and Gemini calls |
| `requirements.txt` | Python dependencies |
| `Images/` | Screenshots used in the documentation |
| `Project Documentation.pdf` | Project write-up |
| `App_link.txt` | Link to the deployed app |

## Run locally

```bash
git clone https://github.com/Chandu0394/AI-Chemist.git
cd AI-Chemist
python -m venv venv
venv\Scripts\activate        # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project root. It is listed in `.gitignore`, so never commit it.

```env
GOOGLE_API_KEY=your_google_api_key
```

Start the app and open http://localhost:8501:

```bash
streamlit run app.py
```

## Example prompt

```text
You are an expert pharmaceutical chemist. Identify the tablets in the image and describe
their purpose, key features, common uses and specifications.
```

## License

MIT. See [LICENSE](LICENSE).
