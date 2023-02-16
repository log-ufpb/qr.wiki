### When to use it

A significance test can be used, for instance, to confirm whether the differences between the average gaps found by two algorithms are worth reporting and do not occur by chance. It relies on a null hypothesis (h0), in which case is that **there are no differences in the average gaps being compared**.

### A few tips

#### Building the sample

Suppose the average gaps found by algorithms A and B are [250, 500, ..., 300], and [251, 480, ..., 350], respectively. Then, the sample, composed of the differences between such values, is [-1, 20, ..., -50].

#### Normality test

Depending on the type of test one wishes to perform, a [normality test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.normaltest.html) might be required. That is the case for parametric tests like the t-test.  For non-parametric tests, such as the [Wilcoxon signed-rank test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.wilcoxon.html), **no assumptions are made on the sample**, and the normality test is not necessary.

Although not strictly necessary, one can apply a normality test on the sample to confirm that it is not normally distributed and justify the choice of employing a non-parametric test.

#### Wilcoxon signed-rank test results

In the case of comparing the results of two algorithms, if the test rejects h0, it means that there is statistical evidence of differences in the average gaps. Otherwise, if it fails to reject h0, no statistical evidence was found of such differences.

### Example of an article with a significance test

[Generating guitar solos by integer programming](https://doi.org/10.1080/01605682.2017.1390528)