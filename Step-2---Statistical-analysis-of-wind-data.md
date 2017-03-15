Now that we can read wind data and manipulate it, it's time to characterize the wind speed to better understand what we're working with. Since we've seen that wind speeds can be highly variable, it's useful to view the data through a statistical lens, in other words: a probability density function.
A PDF will tell directly us how likely we are on any given day to experience a particular event, in this case, how likely the wind is to blow a particular speed. Calculating the pdf is important because it allows us to make more informed calculations of the wind data. Average speed, for example, can be calculated based on the weights of the pdf.


It's important to understand how the wind changes over different time spans, critically, how the resource changes throughout the seasons on a yearly basis. For this we investigate the data from each Jan, Apr, July and Oct and compare it to a yearly total of all 10 years.

![](https://github.com/doublerob7/Wind-Turbine-Design/blob/master/output/step2_histogram_comp)

We can start to see some differences in the above plots, but in order to say anything concrete, we need to calculate some values. Weighted average wind speed and it's corresponding variance will begin to tell us some of the differences:

`Month | Standard Mean | PDF Mean | Variance`

` Jan        9.67          9.35      30.47 `
  
` Apr        9.40          9.12      25.18   `

` Jul        6.95          6.63      11.47   `

` Oct        8.33          8.02      19.45   `

` all        8.63          8.31      23.29 `

Finally, fitting a mathematical distribution to the data will help us predict what we're expected to see in the future. Here two distributions are fitted to the monthly data compiled above: an exponential Weibull and a Rayleigh distribution.

![](https://github.com/doublerob7/Wind-Turbine-Design/blob/master/output/step2_histogram_jan.png)

`Jan Weibull Parameters: 1.625 1.419 0.000 8.392`

`Jan Rayleigh Parameters: 0.000 7.876`

![](https://github.com/doublerob7/Wind-Turbine-Design/blob/master/output/step2_histogram_apr.png)

`Apr Weibull Parameters: 2.783 1.199 0.000 6.001`

`Apr Rayleigh Parameters: 0.000 7.536`

![](https://github.com/doublerob7/Wind-Turbine-Design/blob/master/output/step2_histogram_jul.png)

`Jul Weibull Parameters: 6.899 0.967 0.000 2.597`

`Jul Rayleigh Parameters: 0.000 5.464`

![](https://github.com/doublerob7/Wind-Turbine-Design/blob/master/output/step2_histogram_oct.png)

`Oct Weibull Parameters: 4.792 0.988 0.000 3.668`

`Oct Rayleigh Parameters: 0.000 6.666`

![](https://github.com/doublerob7/Wind-Turbine-Design/blob/master/output/step2_histogram_all.png)

`All Data Weibull Parameters: 4.944 0.924 0.000 3.509`

`All Data Rayleigh Parameters: 0.000 6.991`
