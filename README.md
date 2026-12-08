# CampusBuddy – AI Student Assistant

**An AI-powered student assistant built using n8n, Telegram Bot API and Google Gemini.**

## About the Project

CampusBuddy is a Telegram-based AI assistant designed to help students with their academic activities. It provides study guidance, assignment assistance, exam preparation and subject explanations.

It also maintains conversation history so that students can continue conversations without repeating previously shared information.

## Technologies Used

- **n8n:** Workflow automation
- **Telegram Bot API:** Student communication
- **Google Gemini:** AI-powered responses
- **n8n Data Tables:** Conversation memory
- **JSON:** Structured AI responses

## Key Features

1. Student-friendly AI assistance.
2. Assignment and exam preparation support.
3. Personalized study timetable suggestions.
4. Context-aware follow-up conversations.
5. Conversation history and memory.
6. Main AI model with a backup model.
7. Telegram message formatting.
8. Busy notification when both AI models fail.

## System Workflow

```text
Student
   |
   v
Telegram Trigger
   |
   v
Load Chat History
   |
   v
Google Gemini (Main Model)
   |
   +---- Success
   |       |
   |       v
   |   Save to Memory
   |       |
   |       v
   |   Send Telegram Reply
   |
   +---- Failure
           |
           v
       Backup Model
           |
           +---- Success → Save Memory → Reply
           |
           +---- Failure → Busy Notification
```

## Testing and Development Status

- Telegram message reception: Tested
- AI response generation: Tested
- Conversation memory: Tested
- Follow-up conversations: Tested
- Telegram reply delivery: Tested
- Backup model: Not yet verified in a real failure scenario
- Busy notification: Not yet verified in a real failure scenario
- Multiple simultaneous users: Not yet tested

## Future Improvements

- Improve response speed.
- Add support for images and voice messages.
- Improve message delivery reliability.
- Add a conversation reset command.
- Test multiple simultaneous users.

## Project Status

**Published prototype – ongoing testing and improvements.**

## Author

Developed as a student technology project using workflow automation and generative AI.
