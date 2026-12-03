# Bone Fracture Classification and Segmentation from X-rays

**Course:** INFO-6147 — Deep Learning with PyTorch

This project uses a two-output PyTorch U-Net to classify fractures and
predict fracture masks on FracAtlas X-rays. It includes a 20-image
ChatGPT benchmark and a Gradio demo with independent live Gemini predictions.

## Run in Google Colab

1. Open `FracAtlas_Project.ipynb` in Google Colab.
2. Download [FracAtlas](https://doi.org/10.6084/m9.figshare.22363012).
3. Place `FracAtlas.zip` in `My Drive/FracAtlas_Project/`.
4. Run the notebook in order. Training saves checkpoints under
   `My Drive/FracAtlas_Project/checkpoints/`.
5. For live Gemini predictions, add `GEMINI_API_KEY` in Colab Secrets
   and enable notebook access.