A vehicle requires a few components and you can easily forget one  or two, this is a guide on common errors I still make. I'll try to add gifs where I can to make it more visual.

## Car flipping
If your car goes down and then flips like it thinks its a bugged fished you probably forgot to add colliders to your vehicle. Simply add one ore more colliders to cover the body of the vehicle and it should be better.

## Crazy wheels
You added the suspension script to a wheel and now the wheel models just goes in circles around the car?
Reset your model's transform, if the model isn't on the wheel collider it means your model isn't build around it's center point. You should edit the model to make centered but if you can't you can put it as a child of an empty gameobject and move it so that your model is on the gameobject's local origin and then use the gameobject as wheelmodel in the suspension script. This isn't recommended but should work.

## Car sucked down
If your car looks like it's lowering itself on plays or like you're always on the bottom of the suspensions you might have a collision between the WheelColliders and the body. You can either move you'r WheelColliders away for the body or have the wheels and the body on separate layers that don't collide with each others. Having the wheels on a dedicated layer is advised anyway.