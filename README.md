# Football Predictor
This repository contains the complete **Data-Driven Football Forecasting** system, which uses deep learning to predict English Premier League (EPL) match outcomes and statistics. The project is divided into two main components: a PyTorch-based backend for training and prediction, and a Flask/HTML/JS frontend for an interactive user interface.
## Backend (`football-predictor/`)
The backend is responsible for data processing, model training, and inference.
- **Data Processing**: Fetches and processes historical EPL CSV data, handling feature engineering and normalization.
- **Model**: A multi-task PyTorch model (BiLSTM + Attention) that predicts match outcomes (Home/Draw/Away probabilities), expected goals (xG), and various match statistics (shots, corners, fouls, cards).
- **Training**: Provides scripts to train the neural network and save model checkpoints (`model_best.pt`) and data scalers (`scalers.pkl`).
- **CLI Interface**: Includes a prompt-based UI to interactively select matches and get predictions directly from the terminal.
## Frontend (`football-ui/`)
The frontend is a web-based interface that makes it easy to interact with the trained neural network.
- **Flask Server**: A lightweight API backend (`server.py`) that acts as a wrapper around the `football-predictor` inference logic. It loads the trained model and exposes prediction endpoints to the web.
- **Web Interface**: A single-page application built with HTML, CSS, and JavaScript, featuring a responsive dark theme UI.
- **Features**:
  - Interactive team autocomplete and match date picker.
  - Visual display of match outcome probabilities using animated bars.
  - Detailed predicted scorelines, match statistics (e.g., corners, cards, shots), and recent form analysis.
## Quick Start Overview
1. **Train the Model**: Navigate to `football-predictor/`, download the datasets (as described in its README), and run the training script to generate the model artifacts.
2. **Start the Web UI**: Navigate to `football-ui/`, ensure the web dependencies (like Flask and Flask-CORS) are installed, and run `server.py`. The web interface will be available at `http://localhost:5000`.
For detailed setup and usage instructions, please refer to the individual `README.md` files located in the `football-predictor/` and `football-ui/` directories.
