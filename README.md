# 🎬 Movie Recommendation System

A Streamlit-based Movie Recommendation System that recommends similar movies using **TF-IDF** and **Cosine Similarity**. The application also integrates with the **TMDB API** to fetch movie posters, details, ratings, and discover the latest movies.

## 🚀 Features

- 🔍 Search movies by title
- 🎯 Content-based movie recommendations
- 🎞️ Movie posters fetched from TMDB API
- ⭐ Movie ratings and overview
- 🎬 Latest movies section
- 🌐 Filter by language
- 🎨 Attractive Streamlit UI with custom background
- 📱 Responsive layout

---

## 🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- Scikit-learn
- Requests
- Python-dotenv
- TMDB API

---

## 📂 Project Structure

```
Movie_Recomm/
│
├── app.py
├── README.md
├── assets/
│   ├── clapperboard.png
│   ├── semi-transparent.jpg
│   └── empty.png
│
└── dataset/
    └── movies.csv
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/movie-recommendation-system.git
cd movie-recommendation-system
```

### 2. Create a virtual environment (Optional)

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux/Mac**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 TMDB API Setup

1. Create an account on **The Movie Database (TMDB)**.
2. Generate an API Key.
3. Create a `.env` file in the project root.

```env
API_KEY=YOUR_TMDB_API_KEY
BASE_URL=https://api.themoviedb.org/3/movie
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The app will automatically open in your browser.

---

## 📸 Screenshots

Add screenshots of your application here.

Example:

```
screenshots/
├── home.png
├── recommendation.png
└── latest_movies.png
```

---

## 📌 Future Improvements

- User authentication
- Personalized recommendations
- Movie trailer integration
- Genre-wise recommendations
- Watchlist feature
- Dark/Light mode
- Deployment on Streamlit Cloud

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Shivam Yadav**

GitHub: https://github.com/yshivam2579

LinkedIn: https://www.linkedin.com/in/shivam-yadav-8b2844249

---

## ⭐ Support

If you like this project, don't forget to **star ⭐ the repository**.
