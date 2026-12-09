# AI-VIS26 – AI and Visualization Lab

## Project overview

We are studying how a CNN recognizes clothes in the Fashion-MNIST dataset. Our main question is why the model sometimes predicts **Coat** when the image is actually a **Shirt**.

The project has two parts:
- **Phase I:** Look at the model's predictions and find patterns in its mistakes.
- **Phase II:** Look inside the trained model to better understand those mistakes.

We compare the investigations carried out by our two pairs: a **human-only pair** (no AI assistance) and an **AI-assisted pair**.

## Videos

- **Final presentation (both phases):** [Watch the final presentation](https://drive.google.com/file/d/1qSuTFp8V-aHCp0YdJ67Vrc6F299XCujQ/view?usp=drive_link)
- **Midpoint video (Phase I):** [Watch the progress presentation](https://youtu.be/sk1LoQmr6ag)

## Model and dataset

- **Model:** Convolutional Neural Network (CNN): two convolution layers (16 and 32 filters), a 64-unit hidden layer and 10 class scores
- **Dataset:** Fashion-MNIST
- **Test set:** 10,000 grayscale images, each 28 × 28 pixels (1,000 per class)
- **Classes:** 10 clothing categories
- **Test accuracy:** 87.3%
- **Saved weights:** `fashion_cnn.pth`

Both pairs work with the same model and test set. We did not need to train another CNN for the analysis.

## Phase I – How does the model behave?

We started with a confusion matrix and found **177 of the 1,000 test shirts predicted as coats**, the model's largest single error.

Both pairs then measured the lower sides of the shirts (rows 15–23, columns 2–7 and 20–25 of the image) in different ways:

- **Average side brightness (human-only pair, no AI):** We split the shirts at the median of the average side brightness. The Coat error rates were **6.4%** for shirts with less bright lower sides and **29.0%** for shirts with brighter lower sides.
- **Side-pixel coverage (AI-assisted pair):** We measured the share of side pixels brighter than 0.2. The Coat error rates were **5.5%** for lower coverage (28 of 506) and **30.2%** for higher coverage (149 of 494). Within each of four overall-brightness ranges, higher-coverage shirts still received higher average Coat probabilities.

Both measurements showed a relationship with the Shirt-to-Coat mistakes. Neither one directly measures sleeve length.

## Phase II – What did the model learn?

For Phase II, we examined information from inside the same CNN.

### Saliency maps and occlusion (AI-assisted pair)

- **Saliency maps:** Showed which input pixels the Coat score was most sensitive to. The lower-side sensitivity share was **18%** for correctly classified shirts and **14%** for shirts mistaken for coats, which goes against our expectation.
- **Occlusion:** Covered parts of the images and checked what changed. Covering the lower sides with black pixels changed **90 of 177** Coat mistakes to Shirt (50.8%). Covering an equally sized center region changed **7 of 177** (4.0%). The same lower-side masking also changed **121 of 508** correctly classified shirts to a wrong label.
- **Blur:** Blurring the lower sides instead of blacking them out changed only **8 of 177** mistakes (4.5%).

These results suggest that changing the sides can affect the prediction, but the result depends on *how* the image is changed.

### Activation maps and PCA (human-only pair, no AI)

- **Activation maps:** Compare activity in the last convolutional block for correctly classified shirts, mistaken shirts and real coats. The lower-side share of activity was **26.0%** for correct shirts, **28.3%** for Shirt→Coat mistakes and **28.1%** for real coats: a small difference, but the mistakes resemble the coats.
- **PCA:** Displays the CNN's 64 learned features in two dimensions (keeping 61.2% of the variation). Using all 64 features, **80.8%** of the Shirt→Coat mistakes were closer to the Coat group's center than to the Shirt group's center, compared with **15.7%** of correctly classified shirts.

These are patterns in the model's behavior, **not proof** that any single image feature causes the mistakes.

## Repository files

- `AI-VIS26 Final Presentation.pdf` – Final presentation slides
- `phase1_ai_analysis.ipynb` – Phase I side-pixel coverage analysis (AI-assisted pair)
- `phase1_nonai_analysis.ipynb` – Phase I average side brightness analysis (human-only pair, no AI)
- `phase2_ai_analysis.ipynb` – Phase II saliency and occlusion analysis (AI-assisted pair)
- `phase2_human_only.ipynb` – Phase II activation maps and PCA analysis (human-only pair, no AI)
- `train_fashion_mnist.ipynb` – Model training notebook
- `fashion_cnn.pth` – Trained CNN weights
- `ai-interactions/` – AI interaction records for Phase I and Phase II
- `ai_reflection_midpoint.md` – Midpoint reflection on GenAI use
- `ai4vis_final_reflection.md` – Final reflection on GenAI use
- `team-info.json` – Group members
- `workload.json` – Work distribution

## Running the notebooks

Open a notebook in Google Colab and upload `fashion_cnn.pth` before running the cells. Fashion-MNIST is downloaded automatically.

AI assistance used in Phase II is described in `ai-interactions/phase2_ai_interaction_record.md`.
