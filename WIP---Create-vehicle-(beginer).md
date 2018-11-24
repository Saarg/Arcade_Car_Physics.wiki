# Create a vehicle (beginer)
<img src="https://tof.cx/images/2018/11/24/5ca5d813bb5fb4a0f7525b993ac36cc8.jpg" alt="image of a car" align="right" />
This page describes the easy way to create a new vehicle for your game.<br/>
<br/>
<br/>

## Import existing prefab
The easy way to create a vehicle is to import one of the prefabs on your scene, try to use the one that match the gameplay you're looking for. 
Before you start modifying it we should make sure everything works, for that start by checking all the Inputs variables in the WheelVehicle script are set:
- `Is Player` should be set to true otherwise all inputs all ignored
- `xxxx Input` strings should match input names in Unity
- `Turn Input` should go from (-1, -1) to (1, 1)

Finally you need to set handbrake to false either before or after you press start, the car should now be moving.

## Adjust models
<img align=left src="https://tof.cx/images/2018/11/24/db6b4a77b736b575dea4e929426a3f64.png"/>
Once you've got the prefab in your scene you should change the meshes to your own (better) ones. There are 3 places you'll want to edit for that:<br/>
<br/>
<ul>
<li>Body: All the car's body meshes are in the gameobject Body, they **should not have** a rigidbody and at least one of them should have a collider covering approximately the body. Don't forget to move the exhaust smoke and boost particles where they fir on your mesh.</li>
<br/>
<li>Wheels: All the wheels (usually 4) have their meshes as a child **without** rigidbody or collider. **If you end up changing the gameobject** and not just the mesh you should update the wheel's Trail Emitter's parent and Suspension's Wheel Model accordingly</li>
<br/>
<li>Center of mass: The CenterOfMass gameobject is only a transform but it impacts the car's behavior in great ways. Since you've probably had to move the wheels around you'll need to adjust it too, try to keep it around the center of all wheels.</li>
</ul>
<br/>
Your models should all respect the Z axis as forward and center at (0, 0, 0). This is VERY important for the wheels.

## Values you can easily adjust
Motor torque:

Brake force:

Steer angle and speed:

Downforce

Boost