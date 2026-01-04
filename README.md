# LectioSphere

LectioSphere is a social reading platform that combines a mobile-first React Native client (Expo) with a Django REST backend. It helps readers track books, discover recommendations, follow other readers, post reviews and reading updates, and participate in reading challenges.

## Key Highlights

- Modern mobile UI built with React Native and Expo.
- Backend powered by Django and Django REST Framework with JWT authentication.
- Personalized recommendations using sentence-transformers and scikit-learn.
- Social features: following, posts, likes, and user profiles.
- Scraping tools for sourcing book data (Selenium, BeautifulSoup).
- Automated tests covering API endpoints and recommendation logic.

## Features

- User registration, login (JWT) and profile management
- Virtual shelves (read, currently reading, want to read, custom shelves)
- Book ratings, reviews and social feed
- Following system to see friends' activity
- Reading challenges and personal goals (by books/pages)
- Recommendation engine based on embeddings

## Technology Stack

- Frontend: React Native (Expo), React Navigation, Axios, react-native-paper
- Backend: Django, Django REST Framework, Djoser, Simple JWT
- ML & NLP: sentence-transformers, scikit-learn
- Scraping: Selenium, BeautifulSoup
- DB: (configured in Django settings; typical choices: PostgreSQL, SQLite for dev)

## Project Structure (high level)

- `LectioSphere/` — React Native mobile app (Expo)
- `mysite/` — Django backend and API
- `posts_pics/`, `profile_pics/` — media storage for images

## Where to look first

- API endpoints and tests: `mysite/api/`
- Frontend components and screens: `LectioSphere/components/`
- Project settings: `mysite/mysite/settings.py`

## License

This project is released under the Apache 2.0 License.

