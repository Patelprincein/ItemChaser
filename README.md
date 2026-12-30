# Outstanding Items Chaser

An n8n workflow that finds overdue items in an Excel workbook, writes reminder emails with AI, and saves the approved ones as Gmail drafts. Nothing is sent automatically.

## How it works
- **1. Upload:** a form takes the `.xlsx` workbook.
- **2-4. Read and check:** reads the Read first, Register, Contacts and Settings sheets and flags missing or invalid data.
- **5-6. Find overdue:** sets each item's stage (Reminder 1, Reminder 2, Escalate or Wait) and shows the overdue list.
- **7. Group:** combines items so each person gets one email.
- **8. Write emails:** Gemini drafts each email, then a code node checks it against the workbook.
- **9. Review:** you edit, approve or skip each email.
- **Gmail:** approved emails are saved as drafts.
- **10-11. Mark received:** you tick items that have arrived, and the register is updated.
- **12-13. Finish:** shows the updated list and builds a new Excel file to download.

## Setup
1. Import `Outstanding Items Chaser.json` into n8n.
2. Add your Google Gemini and Gmail credentials.
3. Activate the workflow and open the form URL.
