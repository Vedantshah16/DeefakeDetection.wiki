# Backend

## Overview

The backend is the core processing layer of TrueSight AI. It is responsible for handling API requests, performing inference, managing authentication, and storing detection-related data.

## Main Responsibilities

The backend performs the following tasks:

- Accepts requests from the frontend
- Loads and serves the deepfake detection model
- Handles authentication-related logic
- Verifies Firebase tokens
- Generates prediction results
- Stores and retrieves detection records using SQLite

## Backend Stack

- **FastAPI** for API development
- **Uvicorn** for serving the app
- **PyTorch** and **torchvision** for model inference
- **SQLite** for lightweight local storage
- **passlib** for password hashing
- **python-jose** for JWT handling
- **firebase-admin** for Firebase token verification

## Important Files

### `main.py`
Main FastAPI application entry point. Handles route definitions, request processing, and overall application startup.

### `model.py`
Contains model-loading and inference-related logic.

### `database.py`
Contains helper functions for database operations using SQLite.

### `.env.example`
Template for environment variables required to run the backend.

### `requirements.txt`
Contains Python dependencies required for backend setup.

## Supporting Files

The backend directory also includes several utility and verification scripts such as:

- diagnostic checks
- inference verification
- API verification
- model verification
- integration testing
- evaluation graph generation

These files support debugging, testing, and demonstration of backend reliability.

## Backend Contribution Focus

The backend contribution in this project includes:

- API and request handling
- backend setup and configuration
- model integration
- result processing
- model evaluation support
- testing and diagnostic scripts