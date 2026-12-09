# AI4Vis reflection — Final presentation

## Slide text

- **Phase I.** Both pairs investigated Shirt → Coat errors. The human-only pair used average side brightness. The AI-assisted pair measured side-pixel coverage and checked whether shirts with higher coverage received higher average Coat probabilities within each overall-brightness range.
- **Phase II.** Saliency, masking, and blur helped us test how the model responded to changes in the image. The activation-map and PCA analysis examined where features activated and how the CNN represented the groups.
- **How we worked with AI.** We ran one step at a time, checked the outputs, and refined the next experiment. AI helped most with implementation and follow-up ideas. Interpreting the results required us to check what each measurement actually meant.

## Suggested narration

In Phase I, both pairs found that shirts with brighter lower sides were more often predicted as Coat. The two pairs used different measurements, and the AI-assisted analysis also checked whether shirts with higher side-pixel coverage received higher average Coat probabilities within each overall-brightness range. This gave us a reason to investigate the lower sides further while keeping sleeve length as a hypothesis.

In Phase II, AI helped us implement saliency and occlusion and build comparisons from the outputs. When we saw the 14% saliency result, we had to check what it meant. It was the average share of Coat-score sensitivity in the lower sides of the mistaken shirts, compared with 18% for correctly classified shirts. Blacking out the lower sides changed 50.8% of the errors back to Shirt, but blurring the same regions changed only 4.5%. That follow-up showed how much our result depended on the way we changed the image. The activation maps and PCA offered a complementary view of the model’s internal features.

The most useful way to work with AI was to ask for one step, run it, and come back with the output. That helped us catch unclear interpretations early and build follow-up tests around what the model actually did.
