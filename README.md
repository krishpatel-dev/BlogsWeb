# 🐍 Flask Blog Project - Day 57

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/Flask-2.0.1-000000.svg?logo=flask)](https://flask.palletsprojects.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/krishpatel-dev/BlogsWeb/graphs/commit-activity)

This project is a simple blog application built with Flask that fetches blog posts from an external API and displays them in a clean, responsive layout.

## 📋 Table of Contents
- [Features](#-features)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Application](#running-the-application)
- [Project Structure](#-project-structure)
- [API Endpoints](#-api-endpoints)
- [Contributing](#-contributing)

## ✨ Features

- **Dynamic Blog Posts**: Fetches blog posts from an external API
- **Responsive Design**: Clean and modern UI with responsive layout
- **Individual Post Pages**: View full blog posts on separate pages
- **Simple Navigation**: Easy navigation between home and individual posts

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- Flask 2.0.1 or higher
- Internet connection (to fetch blog posts from the API)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/your-repo.git
   cd your-repo/Proj57_Blog
   ```

2. **Set up a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

### Running the Application

Start the Flask development server:
```bash
python main.py
```

Open your web browser and navigate to:
```
http://localhost:5000
```

## 📁 Project Structure

```
Proj57_Blog/
├── static/
│   └── css/
│       └── styles.css
├── templates/
│   ├── index.html     # Homepage with list of blog posts
│   └── post.html      # Individual blog post page
├── main.py            # Main application file
└── post.py            # Blog post model
```

## 🌐 API Endpoints

- `GET /` - Homepage showing all blog posts
- `GET /post/<int:index>` - View a specific blog post by ID

## 🧪 Testing

1. Start the application:
   ```bash
   python main.py
   ```

2. Open your web browser and test the following:
   - The homepage should display all blog posts
   - Click on "Read" to view individual posts
   - Verify that all posts are properly formatted and styled

## 🤝 Contributing

Contributions are welcome! Here's how you can contribute:

1. Fork the repository
2. Create a new branch (git checkout -b feature/amazing-feature)
3. Commit your changes (git commit -m 'Add some amazing feature')
4. Push to the branch (git push origin feature/amazing-feature)
5. Open a Pull Request

---

<div align="center">
  Made with ❤️ and ☕ by <b>Krish</b>
</div>