# Pup Predict Backend

This project is a Flask-based backend API for predicting dog breeds from images using a pre-trained Keras model. It also fetches breed information from the [API Ninjas Dogs API](https://api-ninjas.com/api/dogs) based on the predicted breed.

## Features
- Accepts image uploads via a REST API endpoint.
- Uses a Keras model (`keras_model.h5`) to predict the dog breed from the image.
- Returns the predicted breed and confidence score.
- Fetches additional breed information from an external API.
- Provides endpoints for image processing and retrieving prediction results.

## Project Structure
```
doggos.py           # Main Flask application and API logic
keras_model.h5      # Pre-trained Keras model for dog breed classification
labels.txt          # List of dog breed labels corresponding to model output
requirements.txt    # Python dependencies
```

## Setup Instructions

### 1. Clone the Repository
```bash
git clone <repo-url>
cd pup-predict-backend
```

### 2. Install Dependencies
It is recommended to use a virtual environment.
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Model and Labels
- Ensure `keras_model.h5` and `labels.txt` are present in the project root.
- `labels.txt` should contain breed names, one per line, matching the model output indices.

### 4. Run the Server
```bash
python doggos.py
```
The server will start on `0.0.0.0:80` by default.

## API Endpoints

### 1. `/process_image` (POST)
- **Description:** Accepts an image file and returns the predicted breed and confidence score.
- **Request:**
    - Form-data with key `image` containing the image file.
- **Response:**
    ```json
    {
      "class": "Golden Retriever",
      "confidence_score": 0.98
    }
    ```

### 2. `/get_response` (GET)
- **Description:** Returns the latest prediction result, including breed information from the external API.
- **Response:**
    ```json
    {
      "class": "Golden Retriever",
      "confidence_score": 0.98,
      "class_info": [
        {
          "name": "Golden Retriever",
          "max_weight": 34,
          "min_weight": 25,
          "max_height": 61,
          "min_height": 51,
          "good_with_children": "yes",
          ...
        }
      ]
    }
    ```

## External API
- [API Ninjas Dogs API](https://api-ninjas.com/api/dogs) is used to fetch breed information.
- The API key is set in `doggos.py` as `API_KEY`. **Replace with your own key for production.**

## Notes
- The model expects images of size 224x224 RGB.
- The server runs in debug mode by default. For production, set `debug=False` and use a production-ready server (e.g., Gunicorn).
- Error handling is implemented for missing files and API failures.

## License
Specify your license here (e.g., MIT, Apache 2.0).

## Author
Add your name or organization here.
