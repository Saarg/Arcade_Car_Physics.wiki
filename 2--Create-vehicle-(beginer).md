# Create a vehicle (beginer)
<img src="https://tof.cx/images/2018/11/24/5ca5d813bb5fb4a0f7525b993ac36cc8.jpg" alt="image of a car" align="right" />
This page describes the easy way to create a new vehicle for your game.<br/>
<br/>
<br/>

## Import existing prefab
The easy way to create a vehicle is to import one of the prefabs on your scene, try to use the one that match the gameplay you're looking for. 
Before you start modifying it we should make sure everything works, for that start by checking all the Inputs variables in the WheelVehicle script are set:
- `Is Player` should be set to true otherwise all inputs all ignored
- `Handbrake` must be false or the car won't move
- `xxxx Input` strings should match input names in Unity
- `Turn Input` should go from (-1, -1) to (1, 1)

## Adjust models
<img align=left src="https://tof.cx/images/2018/11/24/db6b4a77b736b575dea4e929426a3f64.png"/>
<p>
Once you've got the prefab in your scene you should change the meshes to your own (better) ones. There are 3 places you'll want to edit for that:<br/>
<ul>
<li>Body: All the car's body meshes are in the gameobject Body, they should not have a rigidbody and at least one of them should have a collider covering approximately the body. Don't forget to move the exhaust smoke and boost particles where they fir on your mesh.</li>
<li>Wheels: All the wheels (usually 4) have their meshes as a child without rigidbody or collider. If you end up changing the gameobject and not just the mesh you should update the wheel's Trail Emitter's parent and Suspension's Wheel Model accordingly</li>
<li>Center of mass: The CenterOfMass gameobject is only a transform but it impacts the car's behavior in great ways. Since you've probably had to move the wheels around you'll need to adjust it too, try to keep it around the center of all wheels.</li>
</ul>
Your models should all respect the Z axis as forward and center at (0, 0, 0). This is VERY important for the wheels.
<p>

## Values you can easily adjust
<img align=right width="30%" src="https://tof.cx/images/2018/12/22/43599b8230f3be13fd565679c8e60c2b.png"/>

* **Motor torque:** The motor torque curve represents the torque produces by your engine depending on the car speed. The Y axis is the torque in newton per meter and the X axis the speed in km/h, sorry imperial people but we're using metric here. 
The classic curve should start at (0, X) go up a bit (s1, X+n) then down to below zero (s2, -B).
The higher X is the stronger your car starts, the bigger n means you'll accelerate more around s1 speed and s2 will be a bit above your top speed. -B is a negative value to prevent the car going above it's top speed for too long, it's a sort of engine breaking.

* **Brake force:** The brake force is a value in newton per meter. It's simple the torque we can apply against the movement, having a big value on soft suspensions is fun because the back of the car lifts itself. play around with it.

* **Steer angle:** The steer angle is the maximum angle your car can turn. A race war won't need a big value while a drift car should have a bigger value here.

* **Steer speed:** The steer speed influences the rate at which you turn the wheel. A high value will result in a car that's easily lost at high speed while a lower speed will give little more precision on keyboards. This really depends on the gameplay you're aiming for

* **Downforce:** This is the force applied to keep the car down depending on your speed. Basically depends on your center of mass and gameplay. If you notice your car tends to flip in corners you can try to increase this value 

* **Boost:** The boost is defined by it's maximum value, regen and force. It's a force pushing your car so adjust it depending on the mass of your vehicle.