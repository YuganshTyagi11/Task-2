# WhatsApp-Driven Google Drive Assistant

## Overview
This n8n workflow listens to WhatsApp messages from Twilio Sandbox, parses commands, interacts with Google Drive, and can summarize files using OpenAI.

## Default Folder
- `/ProjectX` is used if no folder is provided for LIST or SUMMARY commands.

## Commands
- `LIST /FolderName` – lists files in folder
- `SUMMARY /FolderName` – summarize each file
- `DELETE /path/to/file` – delete file (requires confirmation for bulk)
- `MOVE /source /destination` – move file

## Setup Steps
1. Import `workflow.json` into n8n.
2. Configure Twilio Sandbox for WhatsApp.
3. Set Google Drive OAuth2 credentials in n8n.
4. Create a Google Sheet for audit logs, update `<YOUR_SHEET_ID>` in workflow.
5. Add your OpenAI API key in the `AI Summarize` node.
6. Deploy workflow and test.

## Model
Uses `gpt-4o` for summarization.
