A [NACA airfoil](https://en.wikipedia.org/wiki/NACA_airfoil) is a series of standardized airfoils (or wing cross-sections), developed by the agency now known as NASA. The parameters inside a 4-digit NACA code can be used to parametrically define the equation for the cross section. 

A NACA airfoil is specified by four digits:
- (1) M: maximum chamber as 1/10 fraction of chord
- (2) P: maximum chamber location as 1/10 fraction of chord
- (3 and 4) T: Thickness as 1/100 fraction of chord

For example, NACA 2412 is for an airfoil with a
maximum chamber of 0.2, located 0.4 down the profile,
with a thickness of 0.12 of the chord.

In yFoil, the specific NACA profile can be selected by entering the 4-digit identifier or by adjusting these parameters.

[Learn more about the NACA profile on Wikipedia](https://en.wikipedia.org/wiki/NACA_airfoil#Four-digit_series)

***

Whilst the NACA 00xx series (with no chamber) can be generated with yFoil, the actual equations (upper and lower surface respectivley) for them will also work:

- `chord*5*thickness*(0.2963*sqrt(t)-0.1260*t-0.3516*t^2+0.2843*t^3-0.1036*t^4)`

- `chord*5*thickness*(0.2963*sqrt(t)-0.1260*t-0.3516*t^2+0.2843*t^3-0.1036*t^4)`

Other profiles cannot be reproduced in inventor as they are too complex. Generated yFoil equations approximating common yFoils are given below:

**NACA 2412**

    Upper Surface
    chord * (0.169846*sqrt(t) +0.044997*t -0.413646*t^2 +0.304025*t^3 -0.105892*t^4)
    Lower Surface
    chord * (-0.190246*sqrt(t) +0.209440*t -0.022474*t^2)

**NACA 4412**

    Upper Surface
    chord * (0.166579*sqrt(t) +0.153092*t -0.596570*t^2 +0.419183*t^3 -0.144480*t^4)
    Lower Surface
    chord * (-0.186549*sqrt(t) +0.279092*t -0.098909*t^2)