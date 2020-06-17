This document describes how physics works in Garry's Mod.  
I'm not good at writing.  I'm not even native English user.
So please go easy on me.

## Contents

1. [Units used in Source Engine](#units)
1. [Definitions of common variables](#definitions)
1. [Force](#force)
1. [Torque](#torque)
1. [Gravity](#gravity)
1. [Drag](#drag)
1. [Angular Drag](#angular_drag)
1. [Stress](#stress)
1. [Vehicles](#vehicles)
    1. [Acceleration Force](#vehicles_acceleration)
    1. [Steering](#vehicles_steering)
    1. [Vehicle Parameters](#vehicles_parameters)
---
<h2 id="units">Units used in Source Engine</h2>

Here is a table of units used in Source Engine.

|     Name     | Dimension |             Unit              |
|     ---      |    ---    |             ---               |
| Length       | L         | Hammer Units                  |
| Time         | T         | seconds                       |
| Mass         | M         | kg                            |
| Acceleration | LT⁻²      | Hammer Units / second²        |
| Force        | MLT⁻²     | kg ⋅ (Hammer Units / second²) |
| Impulse      | MLT⁻¹     | kg ⋅ (Hammer Units / second)  |
| Density      | ML⁻³      | kg / Hammer Units³            |

<h2 id="definitions">Definitions of common variables</h2>

These symbols are used over this article.

| Symbol | Value | Unit | Remarks |
|  ---   |  ---  | ---  |   ---   |
| 𝑚 | PhysObj:GetMass()          | kg                    ||
| 𝑡 | CurTime()                  | seconds                ||
| 𝛥𝑡 | FrameTime()               | seconds                ||
| 𝜌 | physenv.GetAirDensity()    | kg / Hammer Units³     | Default is 2 |
| 𝒈 | physenv.GetGravity()       | Hammer Units / second² | Default is (0, 0, −600) |
| 𝒙 | PhysObj:GetPos()           | Hammer Units           ||
| 𝒗 | PhysObj:GetVelocity()      | Hammer Units / second  ||
| 𝜽 | PhysObj:GetAngles()        | degrees                ||
| 𝝎 | PhysObj:GetAngleVelocity() | degrees / second       ||

<h2 id="force">Force</h2>

PhysObj:ApplyForceCenter( 𝑰 ) actually takes an impulse 𝑰 as its argument.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑰 = 𝑚𝒗 = 𝑭𝛥𝑡  

Once it is executed, the velocity is added by 𝛥𝒗  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝛥𝒗 = 𝑰 / 𝑚  

If you want to accelerate the prop by an acceleration 𝒂 by running PhysObj:ApplyForceCenter( 𝑰 ) every 𝛥𝑡 seconds, the impulse 𝑰 should be the following:  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑰 = 𝑚𝒂𝛥𝑡  

If you want the prop have a velocity 𝒗₀ by running PhysObj:ApplyForceCenter( 𝑰 ) once, the impulse 𝑰 should be the following:  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑰 = 𝑚(𝒗₀ − 𝒗)  

<h2 id="torque">Torque</h2>
PhysObj:ApplyTorqueCenter( 𝑻 ) takes an angular impulse 𝑻 as its argument.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑻 = 𝑱𝝎 = 𝝉𝛥𝑡  

𝑱 = diag(𝑱<sub>𝑥</sub>, 𝑱<sub>𝑦</sub>, 𝑱<sub>𝑧</sub>) is the diagonal inertia matrix.
You can get it by creating a VMatrix, then setting its scale to PhysObj:GetInertia().  
Once it is executed, the angular velocity will be added by 𝛥𝝎  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝛥𝝎 = 𝑱⁻¹𝑻

If you want to accelerate the prop by an angular acceleration 𝜶
by running PhysObj:ApplyTorqueCenter( 𝑻 ) every 𝛥𝑡 seconds, the angular impulse is  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑻 = 𝑱𝜶𝛥𝑡  

If you want the prop have an angular velocity 𝝎₀ by running
PhysObj:ApplyTorqueCenter( 𝑻 ) once, the angular impulse is  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑻 = 𝑱(𝝎₀ − 𝝎)  

<h2 id="gravity">Gravity</h2>

If PhysObj:IsGravityEnabled() returns true, the gravity is applied to the prop.
The gravitational acceleration is 𝒈 = physenv.GetGravity() and its unit is Hammer Units / second².

<h2 id="drag">Drag</h2>

If PhysObj:IsDragEnabled() returns true, the drag is applied to the prop.

According to [Valve Developer Wiki][PHYCollision], 
a ratio of the projected area for each axis is stored as `dragAxisAreas` in `compactsurfaceheader_t` structure, in the prop's phy file.

The projected area for each axis 𝑺<sub>𝑝</sub> = (𝑠<sub>𝑝𝑥</sub>, 𝑠<sub>𝑝𝑦</sub>, 𝑠<sub>𝑝𝑧</sub>) is:  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑺<sub>𝑝</sub> = (𝛽<sub>𝑥</sub>𝑠₀<sub>𝑥</sub>, 𝛽<sub>𝑦</sub>𝑠₀<sub>𝑦</sub>, 𝛽<sub>𝑧</sub>𝑠₀<sub>𝑧</sub>)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝜷 = (𝛽<sub>𝑥</sub>, 𝛽<sub>𝑧</sub>, 𝛽<sub>𝑦</sub>) is the value of `dragAxisAreas`.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Note that the 𝑦 component of 𝜷 is 𝛽<sub>𝑧</sub> and the 𝑧 component of 𝜷 is 𝛽<sub>𝑦</sub>.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑺₀ = (𝑠₀<sub>𝑥</sub>, 𝑠₀<sub>𝑦</sub>, 𝑠₀<sub>𝑧</sub>) is the projected area of the AABB of the prop for each axis.  

Using 𝑺<sub>𝑝</sub>, a constant value 𝑲 to calculate the drag is  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑲 = M<sub>pi</sub>² ⋅ 𝑺<sub>𝑝</sub> / 𝑚  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
M<sub>pi</sub> = 0.0254 is a unit conversion value from inches to meters.

The drag 𝑭 is  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑭 = M<sub>pi</sub> ⋅ 0.5 ⋅ 𝜌𝐶[𝑲 ⋅ (𝑻𝒗)<sub>abs</sub>]𝑚𝒗  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&thinsp;&thinsp;
= M<sub>pi</sub>³ ⋅ 0.5 ⋅ 𝜌𝐶[𝑺<sub>𝑝</sub> ⋅ (𝑻𝒗)<sub>abs</sub>]𝒗  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝐶 is the drag coefficient, which can be set by PhysObj:SetDragCoefficient()  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
(There's no function to get it, why??).  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
The default value is 1.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑻 is the transform matrix of the prop, retrieved by PhysObj:GetPositionMatrix().  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑻𝒗 can be easily retrieved by PhysObj:WorldToLocal(PhysObj:GetVelocity()).  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
(𝑻𝒗)<sub>abs</sub> means each component is positive.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
(𝑻𝒗)<sub>abs</sub> = (|𝑥|, |𝑦|, |𝑧|)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
( 𝑻𝒗 = (𝑥, 𝑦, 𝑧) )

[This][Dimensions] says that 1 **foot** is 16 Hammer Units so there’s no place for inches or meters.  
However, the unit conversion value M<sub>pi</sub> is still needed.

- A strange fact: The unit of *Linear Drag* appears in PhysObj:OutputDebugInfo() is **meters**, not Hammer Units.
### References
- [LeakNet/physics_object.cpp at master - UAVXP/LeakNet](https://github.com/UAVXP/LeakNet/blob/master/vphysics/physics_object.cpp#L110-L124)
- [Gmod-vphysics/Physics_Object.cpp at master - DrChat/Gmod-vphysics](https://github.com/DrChat/Gmod-vphysics/blob/master/src/Physics_Object.cpp#L1226-L1253)
- [Gmod-vphysics/CPhysicsObject.cpp at master - Jcw87/Gmod-vphysics](https://github.com/Jcw87/Gmod-vphysics/blob/master/src/CPhysicsObject.cpp#L687-L697)
- [Gmod-vphysics/CPhysicsDragController.cpp at master - Jcw87/Gmod-vphysics](https://github.com/Jcw87/Gmod-vphysics/blob/master/src/CPhysicsDragController.cpp#L52-L60)

<h2 id="angular_drag">Angular Drag</h2>

A constant vector to calculate the angular drag 𝑲<sub>𝑎</sub> is:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑲<sub>𝑎</sub> = (𝑘<sub>𝑎𝑥</sub>, 𝑘<sub>𝑎𝑦</sub>, 𝑘<sub>𝑎𝑧</sub>)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑘<sub>𝑎𝑥</sub> = 
𝑓(𝐽<sub>𝑥</sub>, 𝐴'<sub>𝑥</sub>, 𝐴'<sub>𝑦</sub>, 𝐴'<sub>𝑧</sub>)𝛽<sub>𝑧</sub> + 
𝑓(𝐽<sub>𝑥</sub>, 𝐴'<sub>𝑥</sub>, 𝐴'<sub>𝑧</sub>, 𝐴'<sub>𝑦</sub>)𝛽<sub>𝑦</sub>  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑘<sub>𝑎𝑦</sub> = 
𝑓(𝐽<sub>𝑦</sub>, 𝐴'<sub>𝑦</sub>, 𝐴'<sub>𝑥</sub>, 𝐴'<sub>𝑧</sub>)𝛽<sub>𝑧</sub> + 
𝑓(𝐽<sub>𝑦</sub>, 𝐴'<sub>𝑦</sub>, 𝐴'<sub>𝑧</sub>, 𝐴'<sub>𝑥</sub>)𝛽<sub>𝑥</sub>  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑘<sub>𝑎𝑧</sub> = 
𝑓(𝐽<sub>𝑧</sub>, 𝐴'<sub>𝑧</sub>, 𝐴'<sub>𝑥</sub>, 𝐴'<sub>𝑦</sub>)𝛽<sub>𝑦</sub> + 
𝑓(𝐽<sub>𝑧</sub>, 𝐴'<sub>𝑧</sub>, 𝐴'<sub>𝑦</sub>, 𝐴'<sub>𝑥</sub>)𝛽<sub>𝑥</sub>  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑓(𝐽, 𝑥, 𝑦, 𝑧) = 𝐽(𝑥³𝑦² / 3 + 𝑥𝑦⁴ / 2 + 𝑥𝑦²𝑧²)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑱 = (𝐽<sub>𝑥</sub>, 𝐽<sub>𝑦</sub>, 𝐽<sub>𝑧</sub>)
is the inverse inertia of the prop for each axis,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
retrieved by PhysObj:GetInvInertia().  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑨' = 𝑨 / 2 = (𝐴<sub>𝑥</sub>, 𝐴<sub>𝑦</sub>, 𝐴<sub>𝑧</sub>) / 2
is the half dimensions of AABB of the prop.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝜷 = (𝛽<sub>𝑥</sub>, 𝛽<sub>𝑧</sub>, 𝛽<sub>𝑦</sub>) is the value of `dragAxisAreas`.

The angular acceleration by drag 𝜶 is the following:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝜶 = −𝜌𝐶<sub>𝑎</sub>(𝝎<sub>abs</sub> ⋅ 𝑲<sub>𝑎</sub>)𝝎  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝐶<sub>𝑎</sub> is the angular drag coefficient, can be set by PhysObj:SetAngleDragCoefficient().  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
(There's no function to get it, either.  why??)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
The default value is 1.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝝎<sub>abs</sub> means each component of 𝝎 is positive.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝝎<sub>abs</sub> = (|𝜔<sub>𝑥</sub>|, |𝜔<sub>𝑦</sub>|, |𝜔<sub>𝑧</sub>|)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
(𝝎 = (𝜔<sub>𝑥</sub>, 𝜔<sub>𝑦</sub>, 𝜔<sub>𝑧</sub>))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
The unit of 𝝎<sub>abs</sub> is **radians**/second, not degrees/second.

### References
- [Gmod-vphysics/Physics_Object.cpp at master - DrChat/Gmod-vphysics](https://github.com/DrChat/Gmod-vphysics/blob/master/src/Physics_Object.cpp#L1246-L1251)
- [Gmod-vphysics/CPhysicsDragController.cpp at master - Jcw87/Gmod-vphysics](https://github.com/Jcw87/Gmod-vphysics/blob/master/src/CPhysicsDragController.cpp#L61-L73)

<h2 id="stress">Stress</h2>

PhysObj:GetStress() returns two value: an external stress 𝜎<sub>𝑒</sub>
and an internal stress 𝜎<sub>𝑖</sub>.  Both values have units of kg.  
𝜎<sub>𝑒</sub> means the value of a **giving** force to others,
𝜎<sub>𝑖</sub> means that of a **receiving** force from others.

<h2 id="vehicles">Vehicles</h2>
In this section, `params` means Vehicle:GetVehicleParameters().  

<h3 id="vehicles_acceleration">Acceleration Force</h3>

According to [this][Vehicle Acceleration], the acceleration force 𝐹 is the following:  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![Vehicle Acceleration Sum]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![Vehicle Acceleration Fb]  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑛<sub>𝑤</sub> : Wheels per axle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑛<sub>𝑎</sub> : Number of axles  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝜏<sub>𝑖</sub> : Torque factor of 𝑖-th axle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑟<sub>𝑖</sub> : Radius of wheels of 𝑖-th axle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝛾 : Throttle (−1 ≤ 𝛾 ≤ 1)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝐻 : Horse power of the engine  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
W<sub>hp</sub> = 745 : Watt per horse power  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝜂<sub>𝑔</sub>(𝑘) : Gear ratio at 𝑘-th gear  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝜂<sub>𝑎</sub> : Axle ratio  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝜔<sub>max</sub> : Maximum engine RPM  

If a desired acceleration 𝑎<sub>ref</sub> (or a desired acceleration force 𝐹<sub>ref</sub> = 𝑚𝑎<sub>ref</sub>) is given, the throttle 𝛾 will be the following:  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![Vehicle Desired Throttle]  

where 𝐹<sub>max</sub> is 𝐹(𝛾 = 1).  
Note that the direction of 𝐹 is always the forward vector of the vehicle (Vehicle:GetAngles():Forward()).

<h3 id="vehicles_steering">Vehicle Steering</h3>

Steering amount 𝑠 ranges from -1 to 1.  
Steering angle 𝑆<sub>ang</sub>[degrees] is  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑆<sub>ang</sub> = 𝑆<sub>max</sub>𝑠<sup>𝜁</sup>  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑆<sub>max</sub> : Maximum steering angle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑆<sub>max</sub> = `params.steering.degreesSlow` (|𝒗| ≤ `params.steering.speedSlow`)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝑆<sub>max</sub> = `params.steering.degreesFast` (|𝒗| > `params.steering.speedSlow`)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
𝜁 : Steering exponent, retrieved by `params.steering.steeringExponent`.

<h3 id="vehicles_parameters">Vehicle Parameters</h3>

Miscellaneous facts.  
- `params.body.addGravity` = 𝑘<sub>𝑔</sub> is a multiplier to the gravitational force 𝑚𝒈.  
*Actual gravitational force* = 𝑘<sub>𝑔</sub>𝑚𝒈  
- `params.steering.speedFast` and `params.steering.speedSlow` have the units of (Hammer Units / 17.6).  
They assume that 1 Hammer Unit is 1 inch, actually 1/16 feet though.


[PHYCollision]: https://developer.valvesoftware.com/wiki/PHY#Collision_data_sections "PHY - Valve Developer Community"
[Dimensions]: https://developer.valvesoftware.com/wiki/Dimensions "Dimensions - Valve Developer Community"
[Vehicle Acceleration]: https://github.com/DrChat/Gmod-vphysics/blob/master/src/Physics_VehicleController.cpp#L563-L575 "Gmod-vphysics/Physics_VehicleController.cpp at master - DrChat/Gmod-vphysics"
[Vehicle Acceleration Sum]: https://chart.apis.google.com/chart?cht=tx&chl=\displaystyle%20F=F_b\sum_{i=1}^{n_a}\tau_i%20r_i "F = F_b ∑ τ_i r_i"
[Vehicle Acceleration Fb]: https://chart.apis.google.com/chart?cht=tx&chl=\begin{eqnarray}F_b%26=%26\frac{60\mathrm{W_{hp}}\gamma%20H\eta_g(k)\eta_a}{2\pi\omega_{\mathrm{max}}}%5C%5C%26=%2622350\cdot\frac{\gamma%20H\eta_g(k)\eta_a}{2\pi\omega_{\mathrm{max}}}\end{eqnarray} "F_b = ( 60W_hp γ H η_g(k) η_a ) / ( 2π ω_max ) = 22350⋅( γ H η_g(k) η_a ) / ( 2π ω_max ) "
[Vehicle Desired Throttle]: https://chart.apis.google.com/chart?cht=tx&chl=\displaystyle%20\gamma=\frac{F_{\mathrm{ref}}}{F_{\mathrm{max}}}=\frac{ma_{\mathrm{ref}}}{F_{\mathrm{max}}} "γ = F_ref / F_max = ( m a_ref ) / F_max"