# 🔍 Flask OCR & Translation System

A web application built with **Python**, **Flask**, and **EasyOCR** that extracts text from uploaded images using Optical Character Recognition (OCR), translates the extracted content into Portuguese, and exports the result as a downloadable `.txt` file.

## 📋 Overview

This project combines Computer Vision and Natural Language Processing (NLP) in a lightweight back-end pipeline:

1. **Image Upload & Validation (`/textoExtraido`):** Validates multipart file uploads (`HTTP 400` on missing/empty files) and processes raw image bytes via `EasyOCR` (`en` and `pt` language models).
2. **Automated Translation (`/traducao`):** Translates extracted text segments into Portuguese using the `translate` library.
3. **In-Memory File Export (`/exportar`):** Streams UTF-8 encoded plain-text files directly from memory using `io.BytesIO` and Flask's `send_file` without writing temporary files to disk.

## 📂 Project Structure

```text
flask-ocr-translator/
├── static/              # CSS, JS, and frontend assets
├── templates/
│   ├── index.html       # Image upload interface
│   ├── extracao.html    # Extracted/translated text viewer & editor
│   └── exportar_sucesso.html
├── app.py               # Flask routes, EasyOCR inference, translation, and BytesIO export
├── icone.ico            # Application icon
└── requirements.txt     # Project dependencies
