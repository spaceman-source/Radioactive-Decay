# Radioactive-Decay

Introduction
During this lab, I look into the approximation of the Euler method and compare it to the
analytical solution. The Euler method takes the function N(t) and essentially integrates it
using a finite time step (delta t). In the code, the Euler’s method looks like this
Nnew =Nold 1.0− ∆t
τ .
The analytical method is just the same equation used in chemistry, which gives the precise
answer, which is
Ntrue = Ninitiale−t/τ.
I used a while loop to run the equation, which means the program is going to retrieve
data from tinitial to tfinal, this works like the bounds of an integral. This lab visualizes the
importance of having an infinitely small model time step vs having a finite time step, like in
Euler’s method.
Plot Methods
I did not use Excel to plot my data; instead, I imported the MATLAB library for plotting. I
created variables to store the data points in an array. I defined the variables outside the while
loop. Inside the while loop, I used the append method to store the data from the loop in the
corresponding variable. Lastly, I set up the two plots using the resources from the MATLAB
library. Also, earlier in the code, I imported Matplotlib style so I could change some of the
visuals on the plots.
Analysis
In Figure 1 only the analytical solution is visible this is because the timestep is precise
enough that until the plot is zoomed in or change the line weight it appears to be a perfect
approximation. In figure 2 the Euler method becomes visible and is shown to have lower
estimates than the analytical solution. In figure 3 the Euler solution continues on this path
of being less than the analytical solution , seemingly the gap is the largest at roughly the
midpoint of the curve. Figure 4 continues to show us this trend that we initially saw in figure
3. Figure 5 shows us the deformation of the Euler approximation when we raise the value of
timestep, this curve deforms because of having less data points caused by the larger timestep
value
