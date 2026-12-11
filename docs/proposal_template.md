# 📌 Project Proposal (Draft)

## 📝 Project Title  
Student Performance Tracker

---

## 🔍 Problem Statement  
Many students find it difficult to keep track of their academic performance because they have several subjects, assessments, quizzes, and activities to manage. Sometimes, they also struggle to organize their scores and identify which subjects they are doing well in and which ones need more improvement.
This problem is worth solving because monitoring academic performance helps students become more aware of their progress and understand where they need to focus more. By using a Student Performance Tracker, students can organize their academic records in one application instead of keeping track of everything manually.
The project will use a student dataset containing basic student information, grades and assessment scores, and notes about behavior and class participation. These records will be stored and managed using JSON.
---

## 🎯 Project Objectives  
- Objective 1: To develop an application that allows students to record, view, update, and delete their academic scores.
- Objective 2: To calculate and summarize students' average scores for each subject to help them monitor their academic performance.
- Objective 3: To help students track their academic progress and identify subjects where they need to improve.
## ⚙️ Planned Features  
1. Allows students to enter their subject, assessment name, score, highest possible score, and date.
2. Allows students to view their previously saved assessment scores.
3. Allows students to edit or correct their previously recorded scores.
4. Allows students to delete assessment records they no longer need.
5. Calculates the average scores for each subject and identifies high and low-performing subjects.
6. Allows students to compare their previous and current grades to see if their performance has improved or needs more attention.
---

## ⌨️ Planned Inputs and Outputs  

- **Inputs**  
The program will ask users to provide the following information:
Student name, grade level, section, and ID number.
Subject name.
Assessment name (quiz, test, homework, etc.).
Assessment score.
Highest possible score.
Date of assessment.
Selected option from the main menu.

- **Outputs**  
The program will display:
Saved student information and assessment records.
Updated or deleted score records.
Average scores for each subject.
Subjects with high and low performance.
Comparison of previous and current scores.
Summary of the student's academic progress.

---

## 🧠 Logic Plan  
The program's logic is the step-by-step process of how your Student Performance Tracker works, from when the user opens it until they exit.

### Pseudocode  

START

Load student records from JSON file.

Display the main menu:

1. Record Scores
2. View Score Records
3. Update Scores
4. Remove a Record
5. Check Performance
6. Track Progress
7. Exit

Ask the user to choose an option.

IF user chooses 1:
    Ask for subject and assessment details.
    Save the score to the JSON file.

ELSE IF user chooses 2:
    Display all saved assessment records.

ELSE IF user chooses 3:
    Ask which record to update.
    Edit the selected record.
    Save the changes.

ELSE IF user chooses 4:
    Ask which record to remove.
    Delete the selected record.
    Save the changes.

ELSE IF user chooses 5:
    Calculate the average scores per subject.
    Display the performance summary.

ELSE IF user chooses 6:
    Compare previous and current scores.
    Display the student's progress.

ELSE IF user chooses 7:
    Save all records to the JSON file.
    Display "Thank you for using the program!"

ELSE:
    Display "Invalid choice."

REPEAT until the user chooses Exit.

END



### Flowchart  
Attach or draw a flowchart showing how the program will work.  

---

## 📂 GitHub Repository Link  
Paste your GitHub repository link here:  
`https://github.com/username/project-proposal`  

---
