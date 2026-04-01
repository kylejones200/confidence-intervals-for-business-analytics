# Confidence Intervals for Business Analytics A confidence interval is a range of values that is likely to contain an
unknown population parameter. It is calculated from sample data...

### Confidence Intervals for Business Analytics
A confidence interval is a range of values that is likely to contain an
unknown population parameter. It is calculated from sample data and
indicates how precisely the sample estimates the population parameter.


<figcaption>Photo by <a
href="https://unsplash.com/@jakubzerdzicki?utm_source=medium&amp;utm_medium=referral"
class="markup--anchor markup--figure-anchor"
data-href="https://unsplash.com/@jakubzerdzicki?utm_source=medium&amp;utm_medium=referral"
rel="photo-creator noopener noopener" target="_blank">Jakub
Żerdzicki</a> on <a
href="https://unsplash.com?utm_source=medium&amp;utm_medium=referral"
class="markup--anchor markup--figure-anchor"
data-href="https://unsplash.com?utm_source=medium&amp;utm_medium=referral"
rel="photo-source noopener noopener"
target="_blank">Unsplash</a></figcaption>


If I tell you that a 95% confidence interval for mean is \[12.1, 17.9\],
that interval represents the range of reasonable values, or "good
guesses," for the true (population) mean.

So if someone guesses that the team mean is 9, I would say (confidently)
that they are wrong because 9 is not included in the confidence
internval. But if they guess 15, I would say that is possible since 15
is within the range of reasonable values for the mean.

Confidence intervals are commonly reported for:

- Population means (μ)
- Population proportions (p)
- Differences between two population means or proportions
- Other population parameters like regression coefficients

The confidence level associated with the interval indicates how sure we
can be that the process constructed the interval correctly. Common
confidence levels are 90%, 95%, and 99%.

#### Confidence Interval for a Population Mean
The easiest way to remember this relationship is to think of a
confidence interval as containing all the "good guesses" (for a given
level of confidence) for the parameter that you don't know.

In the formal jargon: If you specify a value in a hypothesis
test --- i.e., you make a guess at a value --- that is not among those
guesses that are "good," logic would tell you to reject the null
hypothesis.

To construct a confidence interval for an unknown population mean (μ)
when the population standard deviation (σ) is known:

1\. Calculate the sample mean (x-bar) from the data

2\. Specify the desired confidence level (e.g. 95%)

3\. Find the z-score (z-alpha/2) from the standard normal distribution
for the appropriate area (alpha/2)

4\. Calculate the margin of error:


5\. The confidence interval is: x-bar ± margin of error


<figcaption>Source: Author</figcaption>


Example:

To find a 95% confidence interval for a population mean (μ) from a
sample of n=100 with sample mean x-bar=27.6, assuming the known
population standard deviation is σ=4:

1\. Sample mean = x-bar = 27.6

2\. 95% confidence level, so alpha = 0.05

3\. alpha/2 = 0.025, so z-alpha/2 = 1.96 from normal table

4\. Margin of error = (1.96 \* 4) / sqrt(100) = 0.784

5\. 95% CI: 27.6 ± 0.784 = (26.816, 28.384)

We are 95% confident that the interval (mean --- Margin of Error, mean +
Margin of Error) contains the true mean of the population. So the
confidence interval gives us a range of plausible values for a
population mean that we didn't measure directly.

#### Confidence Interval for a Population Proportion
To calculate a confidence interval for an unknown population proportion
(p) from a sample:

1\. Calculate the sample proportion (p-hat) from the sample data

2\. Specify the confidence level

3\. Find the z-score from the normal table


4\. Calculate the margin of error: z \* sqrt(p-hat \* (1 --- p-hat) / n)

5\. The confidence interval is: p-hat ± margin of error

Example:

Find a 90% confidence interval for a population proportion from a sample
of 500 where 120 successes were observed.

1.  [p-hat = 120/500 = 0.24]
2.  [90% confidence, so alpha = 0.1]
3.  [Alpha/2 = 0.05, so z-alpha/2 = 1.645]
4.  [Margin of error = 1.645 \* sqrt(0.24 \* 0.76 / 500) =
    0.0337]
5.  [90% CI: 0.24 ± 0.0337 = (0.2063, 0.2737)]

When the sample size is small (e.g. n \< 30), the t-distribution should
be used instead of the normal distribution.


#### Confidence Interval for the Difference Between Two Means
To calculate a confidence interval for the difference between two
population means (μ1 --- μ2):

1.  [Calculate the two sample means (x-bar1, x-bar2)]
2.  [Specify the confidence level]
3.  [Find the z- or t-score from the table]
4.  [Calculate the pooled standard deviation (if population standard
    deviations unknown)]
5.  [Construct the confidence interval]

Example:

Find a 95% confidence interval for the difference between two population
means from the following data:

Sample 1: n1=35, x-bar1 = 128.2, s1 = 15

Sample 2: n2=45, x-bar2 = 122.7, s2 = 12

1\) x-bar1 = 128.2, x-bar2 = 122.7

2\) 95% confidence, so alpha = 0.05

3\) Assuming equal variances, use t-distribution with df = 35+45--2 =
78. t-alpha/2 = 1.991

4\) Pooled estimate of common standard deviation:

s_p = sqrt( ((35--1)\*15² + (45--1)\*12²) / (35+45--2) ) = 13.38

5\) Margin of error = 1.991 \* 13.38 \* sqrt(1/35 + 1/45) = 4.51

6\) 95% CI: (128.2--122.7) ± 4.51 = (0.99, 10.01)

The interval suggests the true difference between the two population
means could plausibly lie between 0.99 and 10.01.

#### Confidence Interval for Other Parameters
Confidence intervals can be constructed for any parameter estimated from
sample data, like regression coefficients, correlations, variance
components, and more. The general process is:

1.  [Obtain the point estimate and its standard error from the sample
    data]
2.  [Specify the confidence level]
3.  [Find the z- or t-score]
4.  [Calculate the Margin of error (ME = z/t-score \* standard
    error)]
5.  [Confidence interval = point estimate ± margin of error]

The methods for calculating standard errors and finding appropriate
reference distributions differ based on the parameter estimated. Most
statistical software can construct confidence intervals automatically.

#### Summary
Confidence intervals provide a range of plausible values for an unknown
population parameter, based on sample data. By specifying a confidence
level like 90% or 95%, the interpretation is that the process used will
capture the true parameter that percentage of the time. Confidence
intervals are a crucial tool for quantifying uncertainty in statistical
estimates.


<figcaption>Source: Author</figcaption>


### Simulating confidence intervals
This is a simple simulation of confidence intervals using this
[site](https://www.rossmanchance.com/applets/2021/confsim/ConfSim.html).


<h1 id="an-error-occurred." class="message">An error occurred.</h1>

Unable to execute JavaScript.

### Example in Excel using Pivot Tables
this video shows how to take data and use pivot tables to calculate
confidence intervals.


<h1 id="an-error-occurred." class="message">An error occurred.</h1>

Unable to execute JavaScript.

Most of the time, we set a confidence level where we are confident that
our interval includes the correct (true value) of the population
parameter 95% of the time. That means we're going to be wrong 5% of the
time. The 5% is called Alpha.

Most of the time, we're going to want to have Alpha on the high side and
low side, so we can say the answer is X plus or minus Y. In most case,
we divide Alpha two to account for error that is above and below the
value of X.

#### Worked example
In these videos I use an addon to Excel called XLstat to calculate the
confidence interval of how long someone spent in the hospital.


<h1 id="an-error-occurred." class="message">An error occurred.</h1>

Unable to execute JavaScript.


<h1 id="an-error-occurred." class="message">An error occurred.</h1>

Unable to execute JavaScript.

### Related Stories
- [[Introduction to Statistics for people who do Business
  Analytics](https://medium.com/@kylejones_47003/introduction-to-statistics-for-people-who-do-business-analytics-26878760a14a)]
- [[Histograms for Business
  Analytics](https://medium.com/@kylejones_47003/histograms-for-business-analytics-fc1a9a8a5f7c)]
::::::::By [Kyle Jones](https://medium.com/@kyle-t-jones) on
[April 20, 2024](https://medium.com/p/c3a1605bfb55).

[Canonical
link](https://medium.com/@kyle-t-jones/confidence-intervals-c3a1605bfb55)

Exported from [Medium](https://medium.com) on November 10, 2025.
