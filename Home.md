### Welcome to the R_LinearRegression_NBAdata wiki

## Load NBA training data in R
Plot b/w Points and Wins shows that our dependent variable is linearly dependent on our independent variables....so a linear model would be a best fit
Make a linear model for dependentvariable PTS (points scored by team) and independentvariable(all)
Check the probability of coefficient being close to zero
Check R square value by removing independent variables
R square changes very less...it means our data is not complex its very easy to make model from this data. Most of our coefficients seem significant
predict PTS and store them in array
Check SSE using sum of square of residuals
it comes out to be very high but RMSE is very less than PTS average value...so its okay
Now, ## Load a sample test data to check if our predictive  model wokrs fine with it.
Use predicted values to find SSE by checking their differnce from original PTS value in test data
Find R square from SST and SSE
R square comes out to be 0.812 which is close to 1 and perfect...
Congratulations!!!! our Linear regression model is working great in R. 