# 26T-M2-AD-P03 – AI-Powered Student Productivity App

**Domain:** App Development (26T-M2-AD)  
**Project ID:** 26T-M2-AD-P03  
**Status:** Documented in catalogue (AI pattern aligned with P01)

---

## Project description
A productivity application that combines task planning, reminders, progress tracking and an AI assistant to help students organize and complete their work.

---

## Scope & design approach
This project is submitted as part of the domain catalogue. The AI assistant pattern is already demonstrated in P01 (T6 AI tip on each technical task).

### Planned feature areas
| Area                  | Description                                              |
|-----------------------|----------------------------------------------------------|
| AI task suggestions   | Next-step and prioritisation help from an AI assistant   |
| Reminders & notifications | Deadline and study reminders via local/push notifications |
| Progress analytics    | Completion rates, streaks, workload balance              |
| Study planning        | Break goals into tasks with time estimates               |

### Shared architecture with P01
- Same Expo + React Native + TypeScript stack  
- AI call isolated in service layer (`getAiSuggestion`) – swap in real LLM API  
- Notifications plugin already configured (`expo-notifications`)  
- Form validation + state management patterns from T3  
- Offline-friendly local task list  

### Catalogue entry in the app
Open the **Catalogue** tab in the Intern Companion App to see this project’s description and focus areas.

### Recommended next steps for full implementation
1. Replace AI stub with OpenAI / Gemini API (or on-device model)  
2. Add study plan and reminder scheduling screens  
3. Progress charts on the dashboard  
4. Student-specific onboarding flow  

---

**Submission:** Project catalogue entry + AI feature proof from T6 of P01.
