Welcome to the pypolarsail wiki!


Sailing for the non sailors:

How to Sail a Sailboat


1. Figure out where you want to go
2. Whichever way it is, do NOT aim the sailboat in that direction
3. Aim the sailboat some other direction
4. Trust me, this is the way sailboaters do it
5. They are heavy drinkers
 - Dave Berry

This may seem in jest, but it is true to it's word.  But maybe there is a reason that sailboaters do they also drink.  This section is written to inform the mathing crowd about the sailing.  There will be a section too on the mathing for the sailing crowd.

Coordinate Frames

We will define the following coordinate systems:

The World Frame (W)
The world frame is just that, the inertial frame that does not rotate or move.  We don't consider earths rotation dynamics here.
x - North
y - East
z - Down  

This choice is made such that it aligns with standard compass conventions/rotations.  When looking down, when starting at north (0deg) and rotating +90deg (+z right hand) you are pointing east. 

The Boat Frame (B)
The boat frame is attached to the boat and rotates and moves with it.  It is the frame that the crew is in.
x - Towards the boats bow
y - Towards starboard (right side of the boat when standing on it and looking forward)
z - Down into the sea (to create a right handed coordinate system)

This choice is made such that at 0deg rotation of the boat, the Boat Frame aligns to the world frame.

The "Truths"

The "truths" are what you would feel if the boat was not moving.  For the dynamics folks it would be the wind in a frame oriented to the align to the boats bow, but as if the frame was not moving (does not include the boats velocity)

TWA: True Wind Angle
True Wind Angle (TWA) in sailing is defined as the angle between the direction of the true wind (the actual wind blowing over the water) and the direction the boat is heading. It represents the wind direction as it would be experienced if the boat were completely stationary.

TWS: True Wind Speed
True Wind Speed (TWS) is the actual speed of the wind relative to a fixed point on the earth's surface (ground or water), independent of any vessel or observer movement. It represents the wind's velocity if you were standing still.

BRG: Bearing
This is the boats "compass" direction or the angle of the boat frame with respect to the world frame.  (We don't consider magnetic variation or the like as we are not performing navigation, just boat performance.)


This is apparent.

This is the wind that the crew on the boat "feel" while it is moving.  So it is a function of both the boat speed and the wind speed (and direction relative to the boat.

AWA: Apparent Wind Angle
This is the angle of the wind as felt by the crew on the moving boat (in the boat frame). 

AWS: Apparent Wind Speed
This is the speed of the wind as felt by the crew on the moving boat (in the boat frame).

So the apparent wind angle and wind speed would be the measurements taken by an anemometer on the boat (typically at the top of the mast).  With boat velocity taken by GPS or paddle wheel boat speed sensor, we can translate the apparent wind to a true wind.  If we have a compass heading, a GPS, or a flux gate (boaty name for a electronic compass), we can translate the wind to the world frame