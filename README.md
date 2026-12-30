# Privacy Policy Analyzer

A Streamlit app that reads a privacy policy and explains it in plain English: what data is collected, who it is shared with, what rights you have, and which clauses raise concerns under GDPR and CCPA.

**Live demo:** [Try the app](https://privacy-policy-analyzer-r84x76qkhh4mfvrd6gvzrx.streamlit.app/)

**Newer version:** [Article 17](https://github.com/ibynazer-ctrl/article17), a full website that also accepts links and PDFs.

![Screenshot of the app](screenshot.png)

## What it does

Paste the full text of a privacy policy and the app returns:

- **Summary:** what the policy means for you in 3 to 5 sentences
- **Data collected:** the types of personal data gathered
- **Sharing and selling:** who receives your data and whether it is sold
- **Your rights:** access, deletion, opt-out and correction
- **Red flags:** concerning clauses rated Low, Medium or High
- **GDPR and CCPA notes:** where the policy appears to meet or fall short of each law

## Example: TikTok's privacy policy

I ran TikTok's privacy policy through the app and checked these findings against the original text:

- **Biometric identifiers:** the policy mentions collecting "faceprints and voiceprints."
- **Keystrokes and clipboard:** the app can collect typing patterns and clipboard contents.
- **Inferred information:** TikTok may infer details such as age, gender and interests from activity.

## How it works

| Part | Technology |
|---|---|
| Interface | [Streamlit](https://streamlit.io) (Python) |
| AI model | Google Gemini through the `google-genai` library |
| Analysis instructions | `prompt.txt`, kept separate from the code |
| Hosting | Streamlit Community Cloud |

**Input checks.** In an early test, I entered only the words "TikTok privacy policy" and the model wrote a full analysis from general knowledge. The app now rejects text under 500 characters, and the prompt tells the model to refuse input that isn't a policy and to use only the text provided.

**Streaming.** Results appear as they are generated, so users don't wait for the whole analysis to finish.

**Retries.** If Gemini is busy, the app retries after 2, 4 and 8 seconds, then tries a lighter backup model.

## Run it locally

```bash
git clone https://github.com/ibynazer-ctrl/privacy-policy-analyzer.git
cd privacy-policy-analyzer
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file with your own [Gemini API key](https://aistudio.google.com):

```
GEMINI_API_KEY=your-key-here
```

Then start the app:

```bash
streamlit run app.py
```

## Security and privacy

- The API key is stored in a git-ignored `.env` file locally and in Streamlit secrets in production.
- The key belongs to a dedicated service account restricted to the Gemini API.
- Policy text is sent to Google for processing and, on the free tier, may be used to improve its models. Paste only public documents.

## Limitations

- The model can miss clauses or misjudge risk levels. Check important findings against the original policy.
- Policies over 100,000 characters must be shortened first.
- This is an automated analysis, not legal advice.

## Author

Ibrahim Nazer, Cybersecurity & Global Policy, Indiana University Bloomington
