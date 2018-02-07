All the related files can be accessed from: 
https://github.com/cnpcshangbo/simscapeFOPD

Before tuning the speed loop, the pitch step response and roll step response should be checked.
In this model, we need to give a step input for both pitch and roll.
We need to launch the Simulink project first and then open the Quadrotor model from the project shortcuts.


This figures shows how to configure a step input.

![image](https://user-images.githubusercontent.com/4831029/35901571-4bf8cf48-0c12-11e8-8db5-55ec96c263b4.png)

Set the step final value:
![image](https://user-images.githubusercontent.com/4831029/35901646-b06213c2-0c12-11e8-8a33-877ba5466793.png)

Then close the project and run the script file called "run_simulink_plot.m"