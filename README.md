````markdown
# Jewelry Type Classification API

This is a Flask-based REST API for classifying jewelry images into one of 10 categories using a MobileNetV3Large-based deep learning model. The API supports image uploads as files or via URLs and returns the top 3 predicted classes along with their probabilities.

GitHub Repository: [https://github.com/kempsly/jewelry_type_api](https://github.com/kempsly/jewelry_type_api)

---

## Features

- Classifies jewelry into 10 categories:
  - ACCESSORIES
  - BRACELETS
  - CHAIN
  - CHARMS
  - EARRINGS
  - ENGAGEMENT RINGS
  - ENGAGEMENT SET
  - FASHION RINGS
  - NECKLACES
  - WEDDING BANDS
- Accepts images via:
  - File upload
  - URL
- Returns top 3 predictions with probabilities
- Health check endpoint to verify API is running

---

## Requirements

- Python 3.8+
- TensorFlow 2.x
- Flask
- Pillow
- Requests
- NumPy

Install dependencies with:

```bash
pip install -r requirements.txt
````

Example `requirements.txt`:

```
Flask
tensorflow
pillow
requests
numpy
```

---

## Setup

1. Clone the repository:

```bash
git clone https://github.com/kempsly/jewelry_type_api.git
cd jewelry_type_api
```

2. Place your trained model weights in the `model/` directory:

```
model/metal_type_model.keras
```

3. Set the model path (optional, defaults to `model/metal_type_model.keras`):

```bash
export MODEL_PATH="model/metal_type_model.keras"
```

4. Run the API:

```bash
python app.py
```

The API will be accessible at `http://127.0.0.1:5002`.

---

## API Endpoints

### 1. Predict Jewelry Type

**URL:** `/predict`
**Method:** `POST`
**Content-Type:** `multipart/form-data` or `application/json`

**Request Examples:**

* **Upload File:**

```bash
curl -X POST -F "file=@/path/to/image.jpg" http://127.0.0.1:5002/predict
```

* **Image URL:**

```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"url":"https://media.tiffany.com/is/image/tco/60011410_PDT_MAIN1X1?hei=1204&wid=1204&fmt=webp"}' \
http://127.0.0.1:5002/predict
```

**Response:**

```json
{
  "success": true,
  "predictions": [
    {"class": "NECKLACES", "probability": 0.5299},
    {"class": "BRACELETS", "probability": 0.415},
    {"class": "CHAIN", "probability": 0.0359}
  ]
}
```

---

### 2. Health Check

**URL:** `/health`
**Method:** `GET`

**Response:**

```json
{
  "status": "ok"
}
```

---

## Model

* Architecture: MobileNetV3Large (pretrained on ImageNet)
* Input size: 224x224 RGB images
* Output: Softmax over 10 jewelry categories
* Custom top layers include batch normalization, dropout, and dense layers

---

## Notes

* Make sure uploaded images are clear and centered for best predictions.
* The API is suitable for development and testing. For production, deploy using a WSGI server such as Gunicorn.
* Logging is enabled to track predictions and errors.

---

## License

This project is licensed under the MIT License.

```

