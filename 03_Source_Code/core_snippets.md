
# Core Source Code Snippets - Online Quiz System

## 1. Quiz Interface & Timer Component (`components/QuizBox.tsx` - Next.js & TypeScript)
Handles question rendering, option selection, state management, and countdown timer.

```tsx
"use client";
import React, { useState, useEffect } from "react";
import styles from "./QuizBox.module.css";

interface Question {
  id: number;
  question: string;
  options: string[];
}

export default function QuizBox({ questions }: { questions: Question[] }) {
  const [currentIndex, setCurrentIndex] = useState<number>(0);
  const [selectedAnswers, setSelectedAnswers] = useState<Record<number, string>>({});
  const [timeLeft, setTimeLeft] = useState<number>(60);

  useEffect(() => {
    if (timeLeft <= 0) return;
    const timer = setInterval(() => setTimeLeft((prev) => prev - 1), 1000);
    return () => clearInterval(timer);
  }, [timeLeft]);

  const handleSelect = (option: string) => {
    setSelectedAnswers({ ...selectedAnswers, [questions[currentIndex].id]: option });
  };

  return (
    <div className={styles.quizContainer}>
      <div className={styles.timer}>Time Left: {timeLeft}s</div>
      <h2>{questions[currentIndex]?.question}</h2>
      <div className={styles.optionsList}>
        {questions[currentIndex]?.options.map((opt) => (
          <button key={opt} className={styles.optionBtn} onClick={() => handleSelect(opt)}>
            {opt}
          </button>
        ))}
      </div>
    </div>
  );
}
```

## 2. Quiz Styling (`components/QuizBox.module.css` - CSS3)
Provides responsive card layout and interactive button styling for the quiz UI.

```css
.quizContainer {
  max-width: 600px;
  margin: 2rem auto;
  padding: 1.5rem;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  background-color: #ffffff;
  font-family: sans-serif;
}

.timer {
  font-weight: bold;
  color: #d9534f;
  text-align: right;
  margin-bottom: 1rem;
}

.optionsList {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-top: 1rem;
}

.optionBtn {
  padding: 0.75rem 1rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  background: #f9f9f9;
  cursor: pointer;
  text-align: left;
}

.optionBtn:hover {
  background-color: #e6f0ff;
  border-color: #0070f3;
}
```

## 3. Next.js API Route for Quiz Evaluation (`app/api/submit/route.ts` - TypeScript)
Validates submitted answers on the server and returns the evaluated score.

```typescript
import { NextResponse } from "next/server";

const ANSWER_KEY: Record<number, string> = {
  1: "Agile",
  2: "Application Programming Interface",
};

export async function POST(request: Request) {
  const { answers } = await request.json();
  let score = 0;

  Object.keys(ANSWER_KEY).forEach((key) => {
    const qId = Number(key);
    if (answers[qId] === ANSWER_KEY[qId]) {
      score++;
    }
  });

  return NextResponse.json({
    score,
    total: Object.keys(ANSWER_KEY).length,
    status: "Completed",
  });
}
```
