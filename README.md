# 🌐 Social Network Recommendation System

## 📌 Project Overview

The Social Network Recommendation System is a Python-based project that analyzes social network connections and user interests to generate personalized recommendations.

This project uses JSON data to store user information, friendships, and liked pages.

It provides two recommendation features:

1. **People You May Know:** Suggests potential friends based on mutual connections.
2. **Pages You Might Like:** Recommends pages based on common interests between users.

The project demonstrates how Python data structures and basic recommendation algorithms can be used to build a simple social networking recommendation system.

## 🎯 Project Objectives

- Understand and process JSON data using Python.
- Display users and their social connections.
- Identify mutual friends between users.
- Recommend potential friends based on mutual connections.
- Recommend pages based on shared interests.
- Practice Python functions, dictionaries, sets, and loops.

## 🛠️ Technologies Used

- Python
- JSON
- Dictionaries
- Sets
- Functions
- List Comprehension
- Sorting Algorithms

## ✨ Project Features

### 1. Display Users and Connections

Displays user information, including:
- User ID
- User name
- Friends
- Liked pages

### 2. People You May Know

Finds potential friends based on mutual connections.

For example, if User A and User C have a common friend, User C can be suggested to User A if they are not already friends.

### 3. Pages You Might Like

Recommends pages based on shared interests.

The system checks which pages other users like and gives higher recommendation scores to pages shared by users who have common interests with the selected user.

## 📂 Project Structure

```text
Social-Network-Recommendation-System/
│
├── data.json
├── main.py
├── README.md

```

## 📊 Data Structure

The project uses a JSON file containing:

- Users: User IDs, names, friends, and liked pages.
- Pages: Page IDs and page names.

Example:

```json
{
  "users": [
    {
      "id": 1,
      "name": "John",
      "friends": [2, 3],
      "liked_pages": [101]
    }
  ],
  "pages": [
    {
      "id": 101,
      "name": "Python Programming"
    }
  ]
}
```

## ⚙️ Installation

Python 3 is required.

No external Python libraries are required because the project uses Python's built-in JSON module.

## ▶️ How to Run the Project

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project folder:

```bash
cd Social-Network-Recommendation-System
```

3. Run the Python program:

```bash
python main.py
```

## 🧠 Concepts Learned

Through this project, I practiced:

- Reading JSON files using Python.
- Working with dictionaries and sets.
- Using loops and conditional statements.
- Creating reusable Python functions.
- Finding mutual connections.
- Using set intersection to identify common interests.
- Sorting recommendation results based on scores.

## 🚀 Future Improvements

- Build a graphical user interface.
- Add more recommendation algorithms.
- Implement a database to store user information.
- Develop a web-based social networking application.
- Improve recommendation accuracy using machine learning.

## 👨‍💻 Author

- GitHub: https://github.com/krishnasharmanp02-dot
- LinkedIn: https://www.linkedin.com/in/krishna-sharma-885468406/

---

⭐ This is one of my beginner Python projects as part of my journey into Data Science and programming.

