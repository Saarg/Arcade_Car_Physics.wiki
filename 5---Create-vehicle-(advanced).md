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

## WheelVehicle script
You can now add the WheelVehicle script to your vehicle, this should automatically add a Rigidbody.

First you need to set the Rigidbody mass to something realistic (1200), around a ton for a light/sports car and to a lot of tons for trucks and tanks.

Then you need to add your wheels to the `Drive Wheel` an `Turn Wheel` lists. The drive wheels are the wheels reacting to the throttle input while the turn wheels are the one reacting to the turn input. Turn wheels needs to be in the front of the vehicle as rear wheel steering isn't supported yet.

Once you've checked that your Inputs are right you can press play to test your car and realize that it's too easy to roll for now. 
That's because we haven't set the center of mass for our vehicle, for that take you empty gameobject `CenterOfMass` 
and set it into the center of mass variable of your wheelvehicle script. You should try to move the `CenterOfMass` around but a good start is between the center of the wheels and the chassis (note that moving it in playmode won't work, you need to do it in editor).

Congratulations you have a vehicle! We'll go into more customization and details later.

## Suspension and trails


## Customization


## Engine sound


## Particles
