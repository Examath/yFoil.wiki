Firstly, obtain the correct parametric equations either by [finding the appropriate profile here](https://github.com/Examath/yFoil/wiki/What-is-a-NACA-profilehttps://github.com/Examath/yFoil/wiki/What-is-a-NACA-profile) or by [downloading and installing yFoil](https://github.com/Examath/yFoil/wiki/How-to-use-yFoil) to generate your own. With yFoil, set the 'Chord Parameter Name' to the name of the parameter for the chord on inventor, or to a fixed value.

Then on Inventor:

1. Create a new sketch on a cross-sectional plane of choice
2. Go to Sketch > Line > Equation Curve

1. Set the x(t) and y(t) to the equations above, replacing chord with the parameter for the required chord length, as shown below:

    ![image](https://github.com/Examath/yFoil/assets/26269676/789d48f9-8542-4106-b4f1-000597a317f9)

1. Repeat (3) for the lower surface:

    ![image](https://github.com/Examath/yFoil/assets/26269676/244c7c28-57bb-44f5-87af-3e04406f6635)

1. By dragging the trailing point of the upper surface equation curve, rotate the upper surface equation curve anticlockwise substantially:

    ![image](https://github.com/Examath/yFoil/assets/26269676/80b4a82f-fe92-4dee-96e0-8c244d15c8c0)

1. Constrain the lower surface equation curve either horizontally or at a set angle with respect to the origin:

    ![image](https://github.com/Examath/yFoil/assets/26269676/3eda9d64-811d-49ce-b560-a28768552d87)

1. Draw a non-vertical line between the surface equation curves to close the loop. Note that for lofting to be successful you cannot make coincident the two curves directly, or constrain the angle of the upper surface equation curve.

    ![image](https://github.com/Examath/yFoil/assets/26269676/076684be-67f8-40c4-b8d2-b44d5a4abf30)

1. Dimension the width of that line to a very small number

   ![image](https://github.com/Examath/yFoil/assets/26269676/33b5b471-f792-46bb-ad9e-de6e2dfb7440)

1. (Optional) If you need to translate the surface equation curves, delete the leading-edge curve to origin constraints (select from left to right), drag the curves away, and dimension as needed.

That’s it. Create another work plane and on it another profile, then loft across.