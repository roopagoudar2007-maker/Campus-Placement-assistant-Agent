# Campus Placement Assistant Agent

## 1. Project Description

The **Campus Placement Assistant Agent** is an AI-powered chatbot designed to help students with campus placement activities. It provides information about placement rules, company drives, student eligibility, and resume skill matching.

The system uses the Google Gemini AI API to understand student questions and provide relevant placement-related responses.

## 2. Objectives

- Provide information about campus placement rules.
- Display upcoming company placement drives.
- Check student eligibility based on CGPA, branch, and backlogs.
- Rank resumes according to company-required skills.
- Maintain previous chat conversations.

## 3. Technologies Used

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python
- **Framework:** Flask
- **AI Model:** Google Gemini
- **API:** Gemini API
- **Data Storage:** JSON file

## 4. Project Features

### 1. Placement Rules
Provides information about college placement rules and requirements.

### 2. Company Drive Information
Displays available company drives, job roles, required CGPA, eligible branches, and drive dates.

### 3. Eligibility Checking
Checks whether students are eligible for company drives based on:
- Department or branch
- CGPA
- Number of active backlogs

### 4. Resume Ranking
Compares candidate resume text with the required company skills and calculates a matching percentage.

### 5. Chat History
Stores previous conversations and displays them when the application is opened again.

## 5. Project Structure

```text
placement-agent/
│
├── app.py
├── config.py
├── index.html
├── chat_history.json
├── requirements.txt
└── README.md
```

## 6. Installation and Setup

**Step 1:** Install Python on your computer.

**Step 2:** Open the project folder in VS Code.

**Step 3:** Install the required Python libraries.

```bash
pip install -r requirements.txt
```

**Step 4:** Set your Gemini API key.

Windows Command Prompt:

```bash
set GEMINI_API_KEY=your_api_key
```

**Step 5:** Run the application.

```bash
python app.py
```

**Step 6:** Open your browser and visit:

```text
http://127.0.0.1:5000
```

## 7. Working Process

1. The student opens the Campus Placement Assistant website.
2. The student enters a placement-related question.
3. The frontend sends the question to the Flask backend.
4. The backend connects with the Gemini AI model.
5. The AI uses the available placement tools to retrieve relevant information.
6. The answer is displayed in the chatbot.
7. The conversation is saved in the chat history.

## 8. Advantages

- Saves students' time.
- Provides quick placement-related information.
- Makes eligibility checking easier.
- Helps compare resumes with company requirements.
- Provides an interactive chatbot interface.
- Maintains previous conversations.

## 9. Future Enhancements

- Student login and registration.
- Upload PDF resumes directly.
- Database integration.
- Admin dashboard for placement officers.
- Email notifications about company drives.
- More advanced resume analysis.

## 10. Conclusion

The Campus Placement Assistant Agent is a useful AI-based application that simplifies campus placement activities. It helps students understand placement rules, check their eligibility, explore company drives, and evaluate resume skills. This project demonstrates how Artificial Intelligence can improve the campus placement process and provide better assistance to students.
