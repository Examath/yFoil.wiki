This program is designed to meet a unique challenge – adding NACA and other airfoils to inventor. The current process of using splines is tedious and not parametric, whilst most other software that can do this is proprietary. Instead, *yFoil* uses curve fitting to generate a pair of simpler equations that closely approximate any given airfoil. These equations can then be copied into inventor.

You can find some equations for common profiles [here](https://github.com/Examath/yFoil/wiki/Common-Profile-Equations).

A [NACA airfoil](https://github.com/Examath/yFoil/wiki/What-is-a-NACA-profile) is a mathematically determined profile (cross section) of a wing for which experiential aerodynamic properties are available. However, the equations for a non-symmetrical NACA airfoil are much too complex to be used in Autodesk Inventor. Alternative methods of importing airfoils into inventor are slow and tedious.
In the simplest terms, what this program does is:

1. Generate points for a NACA profile using its complicated equations, (or import points for a custom profile).
2. Uses regression to fit a simple power-series function to the points.

This equation (which is a function of y, hence the name _yFoil_) can then be copied into inventor. 

The program performs several steps to improve the accuracy of the yFoil equations. This includes concentrating the generated NACA points on the critical leading edge of the profile, moving points between surfaces to ensure the leading point is at the origin, and repeatedly preforming regression till the r2 value is above the minimum setting.
The desktop version of the app is designed to make the process of creating the profiles as seamless as possible: The equations (and the plot) update automatically whenever one of the 8 parameters are changed. Additionally, you can pin the window and copy the equations by clicking their respective buttons.