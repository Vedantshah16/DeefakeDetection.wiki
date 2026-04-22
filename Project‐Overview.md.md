# Project Overview

## Introduction

Deepfakes have become a major challenge in digital media because manipulated content can be used for misinformation, impersonation, and fraud. TrueSight AI was developed as an academic capstone project to explore how artificial intelligence can be applied to detect manipulated media in a practical web-based system.

## Objective

The main objective of the project is to build an accessible web application that can analyze uploaded media and provide a forensic-style verdict indicating whether the media is likely to be real or fake.

## Supported Media Types

The project supports three scan modes:

- Image
- Video
- Audio

## Technology Stack

### Frontend
- React 18
- Vite
- TailwindCSS
- Firebase JS SDK

### Backend
- FastAPI
- Uvicorn
- PyTorch
- torchvision
- SQLite
- passlib
- python-jose
- firebase-admin

## Working Principle

1. The user uploads media through the frontend.
2. The request is sent to the backend via HTTP.
3. The backend processes the media and passes it through the inference logic.
4. The model produces a confidence-based prediction.
5. The result is returned to the frontend and shown to the user.
6. The detection history can be stored and viewed later.

## Project Value

This project demonstrates:

- Applied AI in digital media forensics
- Integration of ML models into web systems
- Secure authentication and backend API design
- End-to-end deployment of an academic AI project