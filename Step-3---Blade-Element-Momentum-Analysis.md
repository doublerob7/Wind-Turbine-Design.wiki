With a better understanding of the characteristics of the wind resource from Step 2, we begin an analysis of the turbine system by looking at the aerodynamics of a turbine blade. To do this, we employ a method called Blade Element Momentum theory, which works by cutting the blade into a number of sections and calculating the forces applied to each section. This analysis will take into account a varying chord length for each section, blade twist and composited wind speed from both inflowing wind and blade rotation.

The first thing of interest is the angle of attack (AoA) of each blade section. This angle determines the major parameters of the aerodynamic system such as the coefficient of lift and the coefficient of drag. The plots below show the local angle of attack in degrees as a function of radius along the turbine blade.

![Angle of attack along turbine blade](https://github.com/doublerob7/Wind-Turbine-Design/blob/master/output/step3_AoA.png)

Because we're using a 2D analysis method applied to a 3D system, we lose the ability to capture radial air flow along the blade, which would result in tip vortices. Fortunately, we have a correction that can be applied to the blade sections, curtesy of Ludwig Prandtl: the Prandtl tip correction.


The graphs below show the force coefficients calculated along the blade in the normal and tangential directions. Normal here means along the axis of the turbine, normal to the blade 'disk', whereas tangential refers to within the blade disk.

![](https://github.com/doublerob7/Wind-Turbine-Design/blob/master/output/step3_force_coeff.png)

Blade loads are calculated based on these force coefficients:

![](https://github.com/doublerob7/Wind-Turbine-Design/blob/master/output/step3_blade_loads.png)

Finally, the blade loads are combined to calculate hub Thrust, Torque and Power of the turbine system (N blades).

    Total Thrust:  43.93 kN
    
    Total Torque:  106.45 kN m
    
    Total Power: 334.43 kW
