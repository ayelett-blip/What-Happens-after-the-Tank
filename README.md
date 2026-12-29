# What Happens After Shark Tank?

I have always loved watching Shark Tank and looking up companies after their pitches to see what actually happened to them. For this project, I wanted to see if I could predict whether a deal would close after the cameras stopped rolling.

Using a Kaggle dataset and additional data I collected, I analyzed 807 deals from seasons 1–15. I looked at factors such as changes in valuation, equity, viewership, and which sharks invested.

I compared random forest and logistic regression models using 5-fold cross-validation. Interestingly, my simplest logistic regression model, using only which sharks invested, performed the best, achieving 58.61% accuracy compared to a baseline of 53.04%.

While the model was not extremely accurate, it was interesting to see which factors helped predict whether a deal would actually close.

**Tools:** Python, pandas, NumPy, Matplotlib, and scikit-learn.
