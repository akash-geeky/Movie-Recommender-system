Movie Recommender System

This is a content-based movie recommendation system that suggests similar movies based on the movie selected by the user.
I built this project to understand how recommendation systems work and how to deploy a machine learning app using Streamlit.

The app shows top 5 recommended movies along with their posters, fetched using the TMDB API.

🔗 Live App: https://movie-recommender-akash.streamlit.app

How this project works

I used a dataset of around 4800 movies

Movie features were vectorized and compared using cosine similarity

When a user selects a movie, the system finds the most similar movies

Movie posters are fetched dynamically using TMDB API

The UI is built using Streamlit

Tech Stack Used

Python

Pandas, NumPy

Scikit-learn

Streamlit

Pickle

TMDB API

Project Files

app.py – Streamlit application code

movie_recommender_system.ipynb – Notebook used for data processing and model creation

movie_dict.pkl – Movie metadata

similarity.pkl – Similarity matrix

requirements.txt – Project dependencies

Large .pkl files are not stored directly in GitHub.
They are downloaded automatically from Google Drive when the app runs.

Run the project locally
git clone https://github.com/akash-geeky/Movie-Recommender-system.git
cd Movie-Recommender-system
pip install -r requirements.txt
streamlit run app.py

Why I built this project

I built this project to:

Learn how recommendation systems work

Practice machine learning with real data

Understand end-to-end deployment using Streamlit

Handle large model files during deployment

Author

Akash
GitHub: https://github.com/akash-geeky
