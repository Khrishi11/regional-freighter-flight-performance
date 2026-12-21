# Regional Freighter: Flight Performance and Stability

Individual coursework for the Flight module (UFMFFK-15-2), UWE Bristol, 2023. I worked out the performance of a twin turboprop regional freight aircraft (MTOW 16,020 kg) from take off to landing in MATLAB, wrote it up as a Pilot's Operating Handbook (POH), and modelled two of its dynamic stability modes in Simulink.

![Rate of climb against velocity at five altitudes](images/rate-of-climb.png)

## Key results (at MTOW)
| Phase | Sea level | 8,000 ft | Change |
|---|---|---|---|
| Total take off distance | 9,037 ft (2,754 m) | 11,496 ft (3,504 m) | 27% longer |
| Best rate of climb | 17.6 m/s | 13.9 m/s | 21% lower |
| Total landing distance (MLW 15,570 kg) | 5,271 ft (1,607 m) | 6,371 ft (1,942 m) | 21% longer |

- **Centre of gravity envelope** plotted from operating empty weight (8,812 kg) to MTOW, bounded by the nose gear load limit and the main gear position.
- **Cruise** found at 12,000 to 20,000 ft from where power available crosses power required, at 100%, 90% and 80% throttle. Higher altitude gave a lower top cruise speed as air density fell.
- **Endurance** worked out from design fuel and fuel consumption at each throttle setting: under 7 hours in every case.
- **Stability:** the phugoid (pitch and speed) took over 3,000 s to settle and the Dutch roll (yaw and roll) over 1,500 s. Both modes were stable, but both were lightly damped.

## How it works
1. **Aircraft data:** weights, wing geometry, engine power and propeller data from the given specification, with ISA air density and speed of sound at each altitude.
2. **Aerofoil data:** NACA 64-210 lift and drag coefficients from JavaFoil, run at 20° flap for take off, clean for climb and cruise, and 35° flap for landing, then corrected from 2D to 3D using the aspect ratio and Oswald efficiency factor.
3. **Take off:** ground run from the standard log equation with rolling friction on dry asphalt, plus the airborne phase to a 35 ft screen height, using a propeller efficiency fitted as a function of Mach number.
4. **Climb:** (thrust available minus drag) × velocity ÷ weight, swept over a velocity range at each altitude to find the best rate of climb.
5. **Cruise:** power required (parasite plus induced drag) against power available, with the intersection giving the top cruise speed.
6. **Landing:** air phase from the 50 ft screen plus ground deceleration under braking.
7. **Stability:** state space models (ẋ = Ax + Bu) in Simulink for the longitudinal phugoid and lateral Dutch roll modes, with cockpit style gauges to show the response.

![Centre of gravity limits](images/cog-limits.png)

![Power available against power required at 90% throttle](images/cruise-power-90-throttle.png)

![Simulink phugoid model and response](images/simulink-phugoid.png)

## Looking back: what I would fix now
Re-checking the code and the POH for this repo turned up some errors I would correct:
- **Sea level take off table:** the ground run reads 2,615 ft, but it should be about 7,171 ft so that it adds up to the 9,037 ft total. This is a typing error in the table; the total is correct.
- **Cruise table units:** the cruise speeds come from a velocity grid in m/s but are labelled knots, and the "fuel consumption" column holds the power at the cruise point (W). The 90% and 80% throttle tables are also swapped compared with the plots.
- **Mass and weight:** MTOW is stored as a weight in newtons (16,020 × g) under a "kg" comment, which makes the script harder to check.
- **Structure:** each altitude is copied out by hand. A loop over an altitude array would cut the script to a fraction of its length and stop copy errors like the ones above.
- **Lightly damped modes:** a real aircraft's phugoid settles far faster, so the next step would be checking the stability derivatives against published data.

## Files
| File | What it is |
|---|---|
| `matlab/Flight.mlx` | Main live script: CG limits, take off, climb, cruise, landing and endurance |
| `matlab/Flight_POH_Calculations_Tables.mlx` | Builds the tables used in the POH |
| `matlab/Flight_POH.m`, `matlab/cog_limits.m`, `matlab/takeoff_distance.m` | Supporting scripts |
| `matlab/assessments/` | Two shorter MATLAB assessments from the module |
| `simulink/Phugoid.slx`, `simulink/Dutch_Roll.slx` | Longitudinal and lateral stability models |
| `docs/POH.pdf` | Pilot's Operating Handbook |
| `docs/Flight_Presentation.pdf` | Presentation of the results |
| `docs/Flight_Sim_Test_Card.xlsx` | Test card from the flight simulator session |

## Tools
MATLAB · Simulink · JavaFoil
