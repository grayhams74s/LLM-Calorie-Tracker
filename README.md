# LLM Calorie Tracker

An experimental Jupyter Notebook that uses OpenAI vision capabilities to identify food from images and estimate nutritional information such as calories, fat, protein, sugar, and fiber.

## Overview

The notebook demonstrates an end-to-end image-analysis workflow:

- Load and display food images with Pillow.
- Convert image files or PIL image objects to Base64.
- Send images and structured prompts to an OpenAI vision-capable model.
- Identify food items and describe their visible characteristics.
- Generate estimated nutritional information in JSON format.
- Compare results across sample foods such as pizza and Greek salad.

## Project structure

```text
LLM Calorie Tracker/
├── CalorieTracker.ipynb
├── images/
│   ├── food_image.jpg
│   ├── greek_salad.png
│   └── pizza_slice.png
├── README.md
└── .gitignore
```

## Requirements

- Python 3
- JupyterLab or Jupyter Notebook
- An OpenAI API key
- `openai`, `python-dotenv`, and `Pillow`

Install the dependencies with:

```bash
python3 -m pip install openai python-dotenv Pillow notebook
```

## Setup

1. Clone or download this repository.
2. Create a `.env` file in the project directory:

   ```text
   OPENAI_API_KEY=your_api_key_here
   ```

3. Start Jupyter:

   ```bash
   jupyter lab
   ```

4. Open `CalorieTracker.ipynb` and run the cells in order.

The `.env` file is excluded from version control and should never be committed.

## Usage

Set `image_filename` to an image inside the `images` directory:

```python
image_filename = "images/pizza_slice.png"
```

Run the image-loading, encoding, and analysis cells to receive a food description and estimated nutritional values.

## Important limitation

All nutritional values produced by the model are estimates based on visible information. Actual values vary with serving size, ingredients, and preparation method. This project is intended for learning and experimentation and should not be used as a substitute for professional medical or nutritional advice.

## Security

Keep API keys in a local `.env` file. Before publishing notebook changes, review both code and saved cell outputs to ensure no sensitive information is included.
