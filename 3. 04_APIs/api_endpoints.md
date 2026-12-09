
# Next.js API Routes - Online Quiz System

## 1. Fetch Quiz Questions
* **Endpoint:** `GET /api/questions`
* **Route File:** `app/api/questions/route.ts`
* **Description:** Returns active quiz questions and options to the Next.js frontend.
* **Sample Response (`200 OK`):**
```json
[
  {
    "id": 1,
    "question": "Which SDLC model is iterative?",
    "options": ["Waterfall", "Agile", "V-Model"]
  }
]
```

## 2. Submit Quiz & Calculate Score
* **Endpoint:** `POST /api/submit`
* **Route File:** `app/api/submit/route.ts`
* **Description:** Receives student answers as JSON and returns the calculated score.
* **Sample Request:**
```json
{
  "answers": {
    "1": "Agile",
    "2": "Application Programming Interface"
  }
}
```
* **Sample Response (`200 OK`):**
```json
{
  "score": 2,
  "total": 2,
  "status": "Completed"
}
```
