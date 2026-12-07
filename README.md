
# AI-VIS26 – AI and Visualization Lab

## Project overview

We are studying how a CNN recognizes clothes in the Fashion-MNIST dataset. Our main question is why the model sometimes predicts **Coat** when the image is actually a **Shirt**.

The project has two parts:
- **Phase I:** Look at the model's predictions and find patterns in its mistakes.
- **Phase II:** Look inside the trained model to better understand those mistakes.

We compare the investigations carried out by our two pairs, including the use of Generative AI during the analysis.

## Model and dataset

- **Model:** Convolutional Neural Network (CNN)
- **Dataset:** Fashion-MNIST
- **Test set:** 10,000 grayscale images, each 28 × 28 pixels
- **Classes:** 10 clothing categories
- **Saved weights:** `fashion_cnn.pth`

Both pairs work with the same model and test set. We did not need to train another CNN for the analysis.

## Phase I – How does the model behave?

We started with a confusion matrix and found **177 shirts predicted as coats**.

We then explored the appearance of the lower sides of the shirts in two ways:

- **Average side brightness:** We compared shirts with lower and higher average brightness around their sides. The Coat error rates were **6.4%** and **29.0%**, respectively.
- **Side-pixel coverage (AI-assisted):** We measured the share of side pixels above a brightness threshold. The Coat error rates were **5.5%** for lower coverage and **30.2%** for higher coverage. This analysis also examined the model's probability scores and overall image brightness.

Both measurements showed a relationship with the Shirt-to-Coat mistakes. Neither one directly measures sleeve length.

**Phase I video:** [Watch the progress presentation](https://youtu.be/sk1LoQmr6ag)

## Phase II – What did the model learn?

For Phase II, we examined information from inside the same CNN.

### Saliency maps and occlusion

The AI-assisted notebook used two techniques:

- **Saliency maps:** Showed which input pixels the Coat score was most sensitive to. The lower-side sensitivity share was **18%** for correctly classified shirts and **14%** for shirts mistaken for coats.
- **Occlusion:** Covered different parts of the images and checked what changed. Covering the lower sides with black pixels changed **90 of 177** Coat mistakes to Shirt. Covering the center changed **7 of 177**. Blurring the lower sides had a much smaller effect.

These results suggest that changing the sides can affect the prediction, but the result depends on *how* the image is changed.

### Activation maps and PCA

Our second Phase II notebook takes a simpler approach:

- **Activation maps:** Compare activity inside the CNN for correctly classified shirts, mistaken shirts, and real coats.
- **PCA:** Displays the CNN's 64 learned features in two dimensions. We also compare distances using the original 64 features.

In the notebook output, mistaken shirts showed a larger lower-side activation share and were more often closer to the Coat group's center in feature space.

These are patterns in the model's behavior, **not proof** that any single image feature causes the mistakes.

## Repository files

- `phase1_ai_analysis.ipynb` – Phase I AI-assisted analysis
- `phase1_nonai_analysis.ipynb` – Phase I second-pair analysis
- `phase2_ai_analysis.ipynb` – Phase II saliency and occlusion analysis
- `phase2_human_only_clean.ipynb` – Phase II activation maps and PCA analysis
- `train_fashion_mnist.ipynb` – Model training notebook
- `fashion_cnn.pth` – Trained CNN weights
- `ai-interactions/` – AI interaction records
- `ai_reflection_midpoint.md` – Midpoint reflection on GenAI use
- `team-info.json` – Group members
- `workload.json` – Work distribution

## Running the notebooks

Open a notebook in Google Colab and upload `fashion_cnn.pth` before running the cells. Fashion-MNIST is downloaded automatically.

**Note:** If `phase2_ai_analysis.ipynb` still loads `fashion_cnn (1).pth`, change that filename in its loading cell to `fashion_cnn.pth` (or upload the file with the expected name).

AI assistance used while developing and reviewing parts of Phase II is described in the Phase II interaction record.
