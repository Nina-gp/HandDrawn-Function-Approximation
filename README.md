# Random Hand-Drawn Function Approximation 🎨🤖

## About the Project

This one was different!  
Instead of using a ready-made math function, I decided to **draw a random curve on paper** and then train an MLP to approximate it.  
Basically, the model had to learn the pattern of my messy sketch.

---

## What I Did

- Converted my sketch image to **grayscale**.
- Used **OpenCV** for edge detection.
- Sampled random points from the edges.
- Sorted all `(x, y)` pairs by `x` (otherwise the model got super confused).
- Split the data into train/test sets.
- Built an MLP, tweaked layers/neurons/epochs with lots of trial and error.

Result?  
The model actually managed to **predict the continuation of my random hand-drawn line**

---

## Challenges

- **Data generation**: At first, I thought about manually collecting points in Paint or Illustrator and saving them as CSV.  
  But after some research I found a way cleaner & faster solution with **OpenCV edge detection**.
- **Choosing the right model**: Like before, I ran into overfitting/underfitting issues and had to experiment with different architectures.

---

## Requirements

```bash
pip install numpy matplotlib opencv-python torch scikit-learn

```

---

## How to Run 🚀

1. Add your **hand-drawn function image** to the project folder.
2. Run the **notebook** to preprocess the image and extract data points.
3. Train the **MLP model**.
4. Compare the **predicted curve** with your **original sketch**
