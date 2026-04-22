# Local Setup

## Prerequisites

Before running the project locally, ensure the following are installed:

- Python 3.13+
- Node.js 18+
- A Firebase project with Google and Phone authentication enabled
- A Firebase Admin SDK service account JSON file

## Backend Setup

1. Open a terminal in the backend folder.
2. Create a virtual environment:
   - `python -m venv venv`
3. Activate the virtual environment.
4. Install dependencies:
   - `pip install -r requirements.txt`
5. Copy `.env.example` to `.env`
6. Fill in the required environment values
7. Add the Firebase service account JSON file in the backend folder
8. Start the backend:
   - `python main.py`

The backend runs on:
- `http://localhost:8000`

## Frontend Setup

1. Open a terminal in the frontend folder.
2. Install dependencies:
   - `npm install`
3. Start the development server:
   - `npm run dev`

The frontend runs on:
- `http://localhost:5173`

## Accessing the Application

After starting both frontend and backend:

1. Open the frontend URL in your browser
2. Register or sign in
3. Upload image, video, or audio
4. View the prediction result and confidence output

## Notes

This project is intended for academic and demonstration use. For production-grade deployment, security hardening, testing coverage, and scalable infrastructure would need further improvement.