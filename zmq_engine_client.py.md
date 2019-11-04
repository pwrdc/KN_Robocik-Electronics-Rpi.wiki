

**compute_power(front, right, up, yaw)**

Returns dictionary of optimal engine thrusts (in range [-1,1]) according to input speed.
* fl - horizontal front left
* fr - horizontal front right
* bl - horizontal back left
* br - horizontal back right
* vl - vertical left
* vr - vertical right
* vb - vertical back
(3 vertical engines are the remains of ROV 3 code, as it was originally designed for it)

Arguments front, right, yaw receive [-1,1] values, positive yaw means rotating clockwise (looking from top side).

Function watches input arguments to fit within range - in case of not doing so reduces all arguments proportionally. Computes engine thrusts pre-setting one of horizontal engine values (horizontal movement is specified by 3 arguments, while there are 4 engines to steer. There is an infinite number of solutions and one of them has to be chosen). Thrusts are optimized so they work equally and with lowest possible load.
