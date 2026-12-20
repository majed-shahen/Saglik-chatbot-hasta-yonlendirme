# Medical Triage Chatbot (Akıllı Sağlık Botu)

A Telegram bot that reads a patient's symptoms, suggests the hospital department to visit and gives an urgency score from 0 to 5. Built as the final project for the Database Management Systems course (BSM202) at Kastamonu University.

This is a student project for guidance only. It does not diagnose and does not replace a doctor.

## How it works

1. The patient writes their symptoms to the Telegram bot.
2. A Zapier workflow sends the message to Google Gemini with a structured system prompt.
3. Gemini returns the suggested department and the urgency score.
4. The result is sent back to the patient and logged as a row in Google Sheets.

## Files

The `.zip` archive contains the system prompt, the workflow logic and screenshots. The project report is included in English and Turkish.

## Tech

Telegram Bot API, Zapier, Google Gemini API, Google Sheets
