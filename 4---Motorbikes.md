WARNING: this page is about tanks that are coming in v1.2 and are currently worked on in the develop branch.
![motorbike view in editor](https://tof.cx/images/2018/12/22/eb46de88c0339ae6163296ed15f2257e.png)

Motorbikes are a bit tricky to get stable. Build them like a car with two wheels obviously and add the motorbike script next to the wheelvehicle script. This script will keep the bike upright and handle leaning to the sides in turns. It also makes wheelies as any motorbike should.
The main flaw of this script is that it requires the rigidbody to have a high angular drag (10), I'm working on way around this.

Disabling the script will disable all the mentioned feature and should be done on collisions or when the bike is dropped to make it act like a normal rigidbody.