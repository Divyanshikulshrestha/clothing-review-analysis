# Clothing Review Sentiment Analysis

**Question:** What do unhappy customers complain about most?

**Answer:** Fit. In a sample of 100 negative reviews, 72 complained about fit, 37 about fabric, 34 about quality and 32 about appearance. A review can have more than one complaint.

## Data
[Women's E-Commerce Clothing Reviews (Kaggle)](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews)

## Method
1. Removed empty and duplicate reviews.
2. Labelled ratings 1–2 as negative and 4–5 as positive, leaving out 3.
3. Trained a TF-IDF and logistic regression model and compared it with VADER.
4. Tagged complaint themes using keywords.
5. Checked the tags against AI labels for 100 negative reviews.

**Tools:** Python, pandas, scikit-learn, VADER, Matplotlib, Seaborn, Google Colab

## Results
![Keyword mentions in negative reviews by department](themes (1).png)

Fit keywords were the most common in every department, especially Bottoms (72%). Trend has only 21 negative reviews.

## Priority fixes
1. **Fit:** check size charts and garment cuts; add model height and garment length.
2. **Fabric:** test for thinness, sheerness and itchiness.
3. **Quality:** inspect seams and test washing durability.
4. **Appearance:** make photos and descriptions match the real item.

## Limitations
- The 100 reviews were labelled by AI, not fully checked by a person.
- Keyword tags often disagreed with those labels, so the chart shows mentions, not confirmed complaints.
- The review text does not prove the cause of a problem.

## How to run
1. Download the dataset from the link above.
2. Open `review_sentiment.ipynb` in Google Colab.
3. Upload the CSV, then run cells 1–4 and 6–8. Cell 5 is optional.

## AI assistance
I used Claude for guidance, code and summary drafting, and for labelling the 100-review sample.
