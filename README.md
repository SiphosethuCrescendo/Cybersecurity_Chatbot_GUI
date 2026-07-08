CyberBot - Cybersecurity Awareness Chatbot
Project Overview
CyberBot is a comprehensive Windows desktop application designed to educate users about cybersecurity best practices through interactive chat, quizzes, and task management. Built with WPF (Windows Presentation Foundation) and C#, it provides a modern, engaging interface for learning about online safety.

Key Features
🤖 Intelligent Chatbot Assistant
Natural language processing for understanding user intent

Personalized greetings and responses using user's name

Categorized cybersecurity knowledge base covering:

Password Safety: Strong password creation, password managers, 2FA

Phishing Prevention: Email safety, suspicious link detection

Scam Detection: OTP protection, social engineering awareness

Safe Browsing: HTTPS, VPNs, public Wi-Fi safety

Privacy Protection: Social media privacy, data sharing, encryption

📝 Task Management System
Add, view, complete, and delete tasks

Set reminders with date/time

Persistent storage using MySQL database

Real-time task list updates

🧠 Interactive Cybersecurity Quiz
11 questions covering various cybersecurity topics

Mix of multiple-choice and true/false questions

Timer (30 minutes) for challenge

Score tracking and performance feedback

Balloon celebration for high scores (8/11 or better)

🎨 Visual Enhancements
Gradient sidebar with animated menu

Profile popup with chatbot information

Emoji picker for chat messages

File attachment support

ASCII art logo display

Floating balloon animations for celebrations

📊 Activity Logging
Automatic logging of user actions

Database storage for audit trail

View recent activity history

Technical Architecture
Technology Stack
Framework: WPF (.NET Framework 4.7.2)

Language: C#

Database: MySQL (via MySql.Data connector)

UI Library: MahApps.Metro IconPacks for modern icons

Tasks Table
sql
CREATE TABLE tasks (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    reminder_date DATETIME,
    is_completed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
Activity Log Table
sql
CREATE TABLE activity_log (
    id INT PRIMARY KEY AUTO_INCREMENT,
    action VARCHAR(255) NOT NULL,
    details TEXT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
Intent Recognition System
Intent	Keywords	Action
add_task	"add task", "remind me to", "create task"	Insert new task into database
show_tasks	"show tasks", "view tasks", "my tasks"	Display task list
complete_task	"complete task", "mark done"	Mark task as completed
delete_task	"delete task", "remove task"	Remove task from database
start_quiz	"start quiz", "play quiz", "quiz me"	Launch cybersecurity quiz
show_log	"show log", "activity log"	Display recent activity
password_help	"password help", "password tips"	Provide password safety tips
phishing_help	"phishing help", "phishing tips"	Provide phishing prevention tips
Installation & Setup
Prerequisites
Windows 7 or later

.NET Framework 4.7.2 or higher

MySQL Server (local or remote)

Visual Studio 2019/2022 (for development)

Database Setup
Install MySQL Server

Create a new database:

sql
CREATE DATABASE cyberbot_db;
Update connection string in DatabaseHelper.cs:

csharp
private string connectionString = "Server=localhost;Database=cyberbot_db;Uid=root;Pwd=your_password;";
Installation Steps
bash

# Navigate to project directory
cd CyberSecurityAwareness_Chatbot_GUI

# Open solution in Visual Studio
# Restore NuGet packages (automatically prompts)
# Build and run the application
Running the Application
Launch Visual Studio

Open the solution file (.sln)

Press F5 or click "Start Debugging"

Ensure MySQL service is running

User Guide
Chat Interface
Send Messages: Type in the input box and press Enter or click Send

Attach Files: Click the 📎 button to attach files

Emojis: Click the 😊 button to insert emojis

View Profile: Click the contact header to view chatbot profile

Task Management
Add Task: Type task description in the task input box

Complete Task: Click ✅ next to a task

Delete Task: Click ❌ next to a task

Refresh: Click 🔄 to refresh task list

Quiz
Type "start quiz" or "play quiz" in chat

Select answers by clicking option buttons

Receive immediate feedback with explanations

View final score and performance feedback

Keyboard Shortcuts
Shortcut	Action
Enter	Send message (when focus on input)
Shift + Enter	New line in input box
Esc	Close popups
Troubleshooting
Database Connection Errors
Problem: "Database error: Unable to connect"
Solution:

Verify MySQL service is running

Check connection string in DatabaseHelper.cs




