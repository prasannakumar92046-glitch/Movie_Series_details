# 🎬 Movie Details Finder

A simple and interactive Movie Details Finder built using **HTML, CSS, and JavaScript**. This project uses the OMDb API to fetch and display information about movies and TV series.

## 🚀 Features

- Search movies and TV series by name.
- Fetch real-time movie information using OMDb API.
- Display movie title and release year.
- Show director and actors.
- Display movie language and awards.
- Show box office collection.
- Display movie description (Plot).
- View movie posters.
- Background image with a cinema-themed design.
- Handle invalid movie searches.

## 🛠️ Technologies Used

- HTML5 – Website structure.
- CSS3 – Styling and background design.
- JavaScript – Functionality and API integration.
- OMDb API – Movie information.

## 📸 Project Preview

The application provides a movie search interface where users can enter a movie name and view its details in a table.

## ⚙️ How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Open the project folder.

3. Open `index.html` using your browser or VS Code Live Server.

4. Enter a movie name in the search box.

5. Click the **Search** button to view movie details.

## 🔑 API Configuration

This project uses the [OMDb API](https://www.omdbapi.com/).

1. Visit the OMDb API website.
2. Get your API key.
3. Add your API key to the JavaScript API URL.

   ```javascript
   let url = `https://www.omdbapi.com/?t=${encodeURIComponent(movieName)}&apikey=YOUR_API_KEY`;
   ```

**Note:** Avoid publishing your private API key in a public GitHub repository. Use a backend to protect it.

## 📂 Project Structure

```text
Movie-Details/
│
├── index.html 
└── README.md
```

## 🎯 Project Objective

The main objective of this project is to understand how JavaScript Fetch API works, how to retrieve data from an external API, convert JSON responses into JavaScript objects, and dynamically display information on a webpage.

## 👨‍💻 Author
By Prasanna

Developed as a learning project to practice frontend web development and API integration.

---

⭐ If you find this project useful, consider giving it a star!
