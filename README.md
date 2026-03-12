# House Price Predictor 🏠

Hello everyone. This is a very basic machine learning project I got from interning at Codveda where I built a Linear Regression model to predict house prices. 

I coded this in Python using pandas and scikit-learn... Obviously.

## The Process

* **The Data:** I imported the dataset using pandas. The file I used is called `train.csv`. Right after loading the data, I ran a command called `df.head()`. I need to see exactly what kind of numbers and text I was working with.
* **The Features ('X'):** A house has dozens of features, but to build a strong foundational model, I kept it simple. I selected just two numerical columns to act as my features:
  * `GrLivArea`: the size of the house in square feet
  * `OverallQual`: the overall quality of the house
* **The Target ('y'):** My target variable was the `SalePrice`. I checked if there were missing values and there was none so... that was good.
* **The Split:** Before training the model, I had to split my data. 80% training, 20% testing.
* **The Training:** Next, I initialized my Linear Regression model using scikit-learn and commanded it to 'fit' the training data... this is basically me training the model.

## The Math

To prove the model actually learned something logical, I printed out its coefficients:
* It adds an additional **$53** for every single additional square foot of space.
* It adds **$32,524** for every one-point increase in the house's quality rating.

## The Results

To see how well the model performed, I gave it the 20% of data it had never seen before—the test set—and asked it to predict the prices. 

This metric told me that, on average, my model's predictions were off by about **$44,000**. Well, thats probably because I used only 2 columns from my dataset as features, if I use more, its bound to come down.

I was basically done here but I wanted to be absolutely sure my model wasn't just getting lucky with an easy test set. So, I implemented **5-Fold Cross-Validation**. It gave me my average R-squared and average Root Mean Squared Error. 

And thats all for today, thanks.
