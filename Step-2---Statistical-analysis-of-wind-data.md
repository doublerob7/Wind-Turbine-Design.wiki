Now that we can read wind data and manipulate it, it's time to characterize the wind speed to better understand what we're working with. Since we've seen that wind speeds can be highly variable, it's useful to view the data through a statistical lens, in other words: a probability density function.
A PDF will tell directly us how likely we are on any given day to experience a particular event, in this case, how likely the wind is to blow a particular speed. Calculating the pdf is important because it allows us to make more informed calculations of the wind data. Average speed, for example, can be calculated based on the weights of the pdf.


It's important to understand how the wind changes over different time spans, critically, how the resource changes throughout the seasons on a yearly basis. For this we investigate the data from each Jan, Apr, July and Oct and compare it to a yearly total of all 10 years.


We can start to see some differences in the above plots, but in order to say anything concrete, we need to calculate some values. Weighted average wind speed and it's corresponding variance will begin to tell us some of the differences:


Finally, fitting a mathematical distribution to the data will help us predict what we're expected to see in the future. Here two distributions are fitted to the monthly data compiled above: an exponential Weibull and a Rayleigh distribution.


