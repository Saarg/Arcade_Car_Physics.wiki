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

To be continued...

