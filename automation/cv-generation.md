# CV creation and translation (Make)

Turns the client's form answers into a draft CV in English, ready for the consultant to review.

<img width="1199" height="385" alt="CV generation workflow in Make" src="https://github.com/user-attachments/assets/103b3b3b-3be5-47f1-83ba-d2462578190b" />

## How it works

1. **Intake:** the client fills in a Google Form with their background.
2. **Template:** the answers fill a Google Docs CV template.
3. **AI:** GPT-4o translates and structures the content into English using [`cv-builder-prompt.txt`](../prompts/cv-builder-prompt.txt). A second prompt, [`cover-letter-prompt.txt`](../prompts/cover-letter-prompt.txt), drafts the cover letter.
4. **Delivery:** the result is saved to the client's folder in Google Drive for the consultant to review.

A person always reviews the CV before it goes to the client.
