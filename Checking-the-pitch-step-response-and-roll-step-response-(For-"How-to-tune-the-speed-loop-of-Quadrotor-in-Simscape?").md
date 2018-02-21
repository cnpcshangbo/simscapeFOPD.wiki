All the related files can be accessed from: 
https://github.com/cnpcshangbo/simscapeFOPD

Before tuning the speed loop, the pitch step response and roll step response should be checked.
In this model, we need to give a step input for both pitch and roll.
We need to launch the Simulink project first and then open the Quadrotor model from the project shortcuts.


This figures shows how to configure a step input.

![image](https://user-images.githubusercontent.com/4831029/35901571-4bf8cf48-0c12-11e8-8db5-55ec96c263b4.png)

Set the step final value:
![image](https://user-images.githubusercontent.com/4831029/35901646-b06213c2-0c12-11e8-8a33-877ba5466793.png)

Then launch the project and run the model.

You should see two curves like this. This proves that the pitch loop and yaw loop are all right. In this way, you are ready to move on to tune the speed loop.

![Pitch loop step response](https://user-images.githubusercontent.com/4831029/35904091-cf62cbae-0c1c-11e8-9c80-255c9f73d622.png)

![Roll loop step response](https://user-images.githubusercontent.com/4831029/35904124-f0cf5d16-0c1c-11e8-9269-3caeda338bb7.png)
