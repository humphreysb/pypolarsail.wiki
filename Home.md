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
The world frame is just that, the inertial frame that does not rotate or move.  We don't consider earths rotation dynamics here. It is refereed to as a NED frame (North East Down):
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


BRG: Bearing
This is the boats "compass" direction or the angle of the boat frame with respect to the world frame.  (We don't consider magnetic variation or the like as we are not performing navigation, just boat performance.)

BTV:  This is the boat's speed across the water.



The "Truths"

The "truths" are what you would feel if the boat was not moving.  For the dynamics folks it would be the wind in a frame oriented to the align to the boats bow, but as if the frame was not moving (does not include the boats velocity)

TWA: True Wind Angle
True Wind Angle (TWA) in sailing is defined as the angle between the direction of the true wind (the actual wind blowing over the water) and the direction the boat is heading. It represents the wind direction as it would be experienced if the boat were completely stationary.

TWS: True Wind Speed
True Wind Speed (TWS) is the actual speed of the wind relative to a fixed point on the earth's surface (ground or water), independent of any vessel or observer movement. It represents the wind's velocity if you were standing still.



This is apparent.

This is the wind that the crew on the boat "feel" while it is moving.  So it is a function of both the boat speed and the wind speed (and direction relative to the boat.

AWA: Apparent Wind Angle
This is the angle of the wind as felt by the crew on the moving boat (in the boat frame). 

AWS: Apparent Wind Speed
This is the speed of the wind as felt by the crew on the moving boat (in the boat frame).



So the apparent wind angle and wind speed would be the measurements taken by an anemometer on the boat (typically at the top of the mast). It measured in the boat frame.

With boat velocity taken by GPS or paddle wheel boat speed sensor, we can translate the apparent wind to a true wind.  

If we have a compass heading, a GPS, or a flux gate (boaty name for a electronic compass), we can translate the true wind to get wind in the world frame. With it in the world frame, we then use it to criticize the local weather forecaster. 

How do we say this mathematically:

Insert vector math here.




Points of Sail

![Points of Sail](https://github.com/humphreysb/pypolarsail/blob/main/images/points-of-sail-large.jpg)

Sailboats all sail the same way, but with differing performance while doing so.  You can sail directly into the wind; in fact if you try to and the boat stops, you can end up tempoarily stuck "in irons" (unable to maneuver).  So when you need to change the wind from one side of the boat to the other, bringing the bow "through the wind", you are tacking.  If you are sailing downwind, the wind behind you, and you need to switch the wind from one side to the other, you are gybing.  Both these manuevers is where the crew earns their grog.  Speed and smoothness in the execution of a tack or gybe determines the loss of boat speed that occurs due to the manuever.

Upwind sailing is a challenge in that you can only sail within about 45deg of the true wind angle.  This is typically when the boat is healed (rolled) the most.  Sailing any closer to the wind (aka "higher") and performance radpidly decreases (aka "pinching").  The 45deg value varies by boat; the lower the number the better ("pointing") performance of the boat.  Nothing is more frustrating than watching a boat out point you when trying to race straight upwind.  When you are sailing close hauled, the boat speed and the true wind speed vectors are in opposition (45deg separated, but opposing direction) and therefore the apparent wind speed is high.  When apparent winds get too high for a sail/boat configuration, sailmakers make money. Close hauled is also referred to as "beating" because you are beating into the waves.  

Reaching never happens.  Or at least it feels like it doesn't when out cruising.  In "club racing", the bouy courses are setup so that it doesn't happen.  Why?  Because it is easy.  The boat is fast and well balanced.  The exception here is if you are in rough seas; the boat is fast but you are rolling due to taking waves "on the beam" (side of the boat).

Downwind sailing is fun till it isn't.  The boat velocity and the wind velocity are getting nearly aligned.  This means the apparent wind is dropping.  And relative to the waves, you now have "fair winds and following seas".   Broad reaching is typically the fastest point of sail when going downwind.  As the boat is sailed "deeper" downwind towards a "run", the boats performance starts to drop along with it's stability/controlability (where things go "not fun").




Other topics:  
Sails: Jib, Main, Spinniker, Asym, Code 0
What goes wrong: Rounding up, Sailing by the lee, broaching
Polars
Explination of Race Course 



