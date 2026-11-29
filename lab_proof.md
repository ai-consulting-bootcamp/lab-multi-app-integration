# Telegram screams, Sheets remembers

## Use case

An industrial distributor's inside sales team receives requests for quotations through a dedicated Telegram bot. Each incoming message creates a row in the `Requests` tab with status `New`, giving the team a shared queue for follow-up. This removes manual copying and makes it easier to see when a request was logged.

## Workflow

`Telegram Trigger (Message) → Normalize Request (Edit Fields) → Append Request (Google Sheets)`

[Download the n8n workflow export](workflow.json). The export omits credential references and the private spreadsheet URL. After importing it, select local credentials and set the Google Sheets document URL. Use a tab named `Requests` with the five headers below in row 1. Append Request uses **Append Row** and **Map Automatically**, which matches the normalized keys to the sheet headers.

## Field mapping

| Sheet column | Source and transformation |
| --- | --- |
| Timestamp | `$now.toUTC().toISO()` records when n8n transforms the item, in UTC. |
| Sender | `message.from.username`, then first name, then sender ID converted to a string. Defaults to `Unknown`. |
| Chat | `String(message.chat.id)` preserves the chat identifier as a string in the normalized item. |
| Message text | `message.text`, with an empty-string fallback if the field is absent. |
| Status | The literal `New` marks a newly logged request. |

## Evidence from the RFQ-101 run

The Telegram trigger output, Edit Fields output and Google Sheets row below come from the same test message. Telegram identifiers and sender details are pseudonymized consistently. The message text, timestamps and status are preserved.

### 1. Telegram Trigger output

```json
[
  {
    "update_id": 100001,
    "message": {
      "message_id": 2,
      "from": {
        "id": 100002,
        "is_bot": false,
        "first_name": "Lab",
        "last_name": "User",
        "username": "lab_sender",
        "language_code": "en"
      },
      "chat": {
        "id": 100002,
        "first_name": "Lab",
        "last_name": "User",
        "username": "lab_sender",
        "type": "private"
      },
      "date": 1795987819,
      "text": "Please quote 2 centrifugal pumps for RFQ-101"
    }
  }
]
```

### 2. Normalize Request output

```json
[
  {
    "Timestamp": "2026-11-29T21:30:43.448Z",
    "Sender": "lab_sender",
    "Chat": "100002",
    "Message text": "Please quote 2 centrifugal pumps for RFQ-101",
    "Status": "New"
  }
]
```

### 3. Google Sheets result

The sample RFQ appeared on row **3** of the `Requests` tab. All five cell values matched the normalized item. The earlier `/start` command occupied row 2.

| Timestamp | Sender | Chat | Message text | Status |
| --- | --- | --- | --- | --- |
| 2026-11-29T21:30:43.448Z | lab_sender | 100002 | Please quote 2 centrifugal pumps for RFQ-101 | New |

## Operational risk and detection

**Message text** is the field most likely to be missing when the input varies. A photo can arrive without `message.text`, so the current fallback can produce a blank cell even when the append succeeds. The earlier `/start` row also shows that commands can enter the sales queue. To detect both cases, test a regular request, a photo and a command, and check exactly which rows appear. For operational use, add a filter before the append that requires non-empty text and excludes bot commands.
