https://raw.githubusercontent.com/rweigel/stats/refs/heads/main/project/README.md 

## Related Work

Swalwell et al. (2018) studied how the start, peak, and end times of solar flares are recorded. They found that the reported average duration of X-class flares before May 1997 was about 2.5 times as long as it was after May 1997. Their work shows why changes in how flares are timed matter when comparing results across years.

Bowen et al. (2013) found that the decay phase generally lasted longer than the rise phase in their sample. The rise phase accounted for about one-third of the total flare duration, while the decay phase accounted for about two-thirds. In my 2023 dataset, the rise phase accounted for slightly more than half of the total duration on average. This difference provides a starting point for comparing flare durations across samples.
##  Project Objective and Data Analysis
I used MATLAB to compare the rise and decay times of solar flares. I started with flares observed in 2023. The mean rise time was 11.19 minutes, and the mean decay time was 10.24 minutes. I compared the two phases using density plots, box plots, and bar graphs. A paired Z-test did not find enough evidence to conclude that the mean rise time was longer than the mean decay time (\(p = 0.111\)).

Next, I divided each flare’s rise and decay times by its total duration. I made the same types of plots for these fractions and ran a second paired Z-test. On average, the rise phase accounted for 52.43% of the total duration, while the decay phase accounted for 47.57%. This time, I rejected the null hypothesis of equal mean fractions (\(p < 0.001\)).

I then repeated the analysis year by year from 1975 to 2023. The test on the normalized fractions found a significantly larger mean rise fraction in 22 of the 49 years at the 5% significance level. I also grouped flares from all years into classes A, B, C, M, and X and repeated the plots and tests for each class.



## References

1. Swalwell, B., Dalla, S., Kahler, S., et al. (2018). The Reported Durations of GOES Soft X-Ray Flares in Different Solar Cycles. *Space Weather, 16*, 660–666. https://doi.org/10.1029/2018SW001886

2. Bowen, T. A., Testa, P., & Reeves, K. K. (2013). Multi-Wavelength Observations of Solar Flares with a Constrained Peak X-Ray Flux. *The Astrophysical Journal, 770*, 126. https://doi.org/10.1088/0004-637X/770/2/126
