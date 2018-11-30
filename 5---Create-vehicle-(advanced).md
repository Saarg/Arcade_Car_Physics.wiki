# SOON - Create vehicle (advanced)
**This is a work in progress, it is still incomplete**

This guide describes the step needed to create a vehicle from an empty gameobject, it is NOT recommended to do this if you haven't experimented and looked at the prefabs. Getting a vehicle that feels right for your gameplay will require some experimenting from your part.

## Layout
First you'll want to create an empty gameobject and place it above the ground where you want to create the vehicle.
Then you need to create children gameobjects to get to this hierarchy:
```
Vehicle
├── Body
├── Front Left Wheel
├── Front Right Wheel
├── Back Left Wheel
├── Back Right Wheel
├── CenterOfMass
├── SmokeParticle (optional)
├── BoostParticle (optional)
```
The number of wheel may vary depending of what you want but you'll at least need two...

## Wheels
Now you need to add WheelColliders to the wheels and have the wheel models as children of their colliders, make sure they are in (0,0,0)! For now we'll leave the WheelColliders default values, they work great for a start and we'll adjust them once we can test ride the vehicle.

Add the suspension.cs script to the wheels and set their wheel models, with this the models will follow the suspensions movement. If you notice that the rotation of the wheels are wrong you can use the `local rot offset` variable to adjust this.

## WheelVehicle script
You can now add the WheelVehicle script to your vehicle, this should automatically add a Rigidbody.

First you need to set the Rigidbody mass to something realistic (1200), around a ton for a light/sports car and to a lot of tons for trucks and tanks.

Then you need to add your wheels to the `Drive Wheel` an `Turn Wheel` lists. The drive wheels are the wheels reacting to the throttle input while the turn wheels are the one reacting to the turn input. Turn wheels needs to be in the front of the vehicle as rear wheel steering isn't supported yet.

Once you've checked that your Inputs are right you can press play to test your car and realize that it's too easy to roll for now. 
That's because we haven't set the center of mass for our vehicle, for that take you empty gameobject `CenterOfMass` 
and set it into the center of mass variable of your wheelvehicle script. You should try to move the `CenterOfMass` around but a good start is between the center of the wheels and the chassis (note that moving it in playmode won't work, you need to do it in editor).

Congratulations you have a vehicle! We'll go into more customization and details later.

## Customization
Motor torque: The motor torque curve represents the torque produces by your engine depending on the car speed. The Y axis is the torque in newton per meter and the X axis the speed in km/h, sorry imperial people but we're using metric here. 
The classic curve should start at (0, X) go up a bit (s1, X+n) then down to below zero (s2, -B).
The higher X is the stronger your car starts, the bigger n means you'll accelerate more around s1 speed and s2 will be a bit above your top speed. -B is a negative value to prevent the car going above it's top speed for too long, it's a sort of engine breaking.

Brake force: The brake force is a value in newton per meter. It's simple the torque we can apply against the movement, having a big value on soft suspensions is fun because the back of the car lifts itself. play around with it.

Steer angle: The steer angle is the maximum angle your car can turn. A race war won't need a big value while a drift car should have a bigger value here.

Steer speed: The steer speed influences the rate at which you turn the wheel. A high value will result in a car that's easily lost at high speed while a lower speed will give little more precision on keyboards. This really depends on the gameplay you're aiming for

Downforce: This is the force applied to keep the car down depending on your speed. Basically depends on your center of mass and gameplay. If you notice your car tends to flip in corners you can try to increase this value 

Boost: The boost is defined by it's maximum value, regen and force. It's a force pushing your car so adjust it depending on the mass of your vehicle.

## Engine sound


## Particles
