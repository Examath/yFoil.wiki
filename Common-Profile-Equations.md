**NACA 00xx**

Whilst the symmetrical NACA 00xx series (with no chamber) can be generated with *yFoil*, the actual equations (upper and lower surface respectivley) for them will also work:

- `chord*5*thickness*(0.2963*sqrt(t)-0.1260*t-0.3516*t^2+0.2843*t^3-0.1036*t^4)`

- `chord*5*thickness*(0.2963*sqrt(t)-0.1260*t-0.3516*t^2+0.2843*t^3-0.1036*t^4)`

Other profiles cannot be reproduced in inventor as they are too complex. Generated *yFoil* equations approximating common profiles are given below:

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

**GOE 567**

    Upper Surface
    chord * (0.200575*sqrt(t) +0.188231*t -0.608600*t^2 +0.221829*t^3)
    Lower Surface
    chord * (-0.191433*sqrt(t) +0.222200*t +0.164228*t^2 -0.195805*t^3)