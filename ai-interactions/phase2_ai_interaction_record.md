# AI interaction record — Phase II

**Project:** AI-VIS26 · Fashion-MNIST Shirt → Coat analysis  
**Tool:** ChatGPT  
**Notebook:** `phase2_ai_analysis.ipynb`

The prompts below are summaries of the requests and follow-ups. The results come from the notebook’s saved outputs.

## 1. Build on Phase I

**AI suggestion and our decision.** We worked through the setup one cell at a time, loaded the shared CNN weights, and reused the Fashion-MNIST test set. We compared 508 correctly classified shirts with 177 shirts predicted as Coat. This carried the Phase I error pattern into Phase II using the same model and data.

## 2. Check the lower-side hypothesis with saliency

**AI prompt**

> What are saliency maps, and what does the 14% for the lower sides mean?

**AI suggestion and our check.** We visualized the absolute input gradient of the Coat score and measured the share inside the lower-side regions for each shirt. We checked the distributions as well as the averages. The average share was 14% for shirts predicted as Coat and 18% for correctly classified shirts.

**What we refined.** We clarified that 14% is a share of gradient magnitude, averaged across the error group. It does not count how many errors the sides caused. We added a text cell explaining that the result did not support our expectation of higher lower-side sensitivity in the error group.

## 3. Test what changes when we mask an image region

**AI prompt**

> How can we check whether the lower sides affect predictions more than another part of the image?

**AI suggestion and our check.** We compared blacking out the lower sides with blacking out an equally sized center region. We plotted the drop in the raw Coat score, then checked the new predicted labels. Of the 177 Shirt → Coat errors, 90 (50.8%) changed to Shirt after lower-side masking, compared with 7 (4.0%) after center masking. Lower-side masking also changed 121 of 508 originally correct Shirt predictions (23.8%) to a wrong label.

**What we refined.** We separated changes in the Coat score from changes in the predicted class. We kept the results for originally correct shirts because they show the cost of the same perturbation.

## 4. Check whether the result depends on how we mask

**AI prompt**

> Would blurring the lower sides give the same result as blacking them out?

**AI suggestion and our check.** We applied Gaussian blur to the same regions and compared the original, blacked-out, and blurred versions of one test shirt. The example illustrated the difference we measured across the full error group. Blurring the lower sides changed 4.5% of Shirt → Coat errors to Shirt, compared with 50.8% for black masking.

**What we concluded.** Lower-side changes can affect the prediction, and the effect depends on the perturbation. Saliency measures local sensitivity, while masking tests the response to a larger change. These experiments leave sleeve length as a hypothesis.

## What we learned about using AI

AI helped turn a broad question into runnable experiments and helped us explain the plots in plain language. Interpretation needed the most care. We ran each step, shared its output, checked what each number represented, and revised the next step accordingly. The blur comparison was the most useful follow-up because it showed how strongly the result depended on the perturbation.
