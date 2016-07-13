A quick guide to the setting up and running BXD: Synthesis.

1. Create/Configure the wireless loopback adapter needed to establish communication between the driver station and the FakeFPGA library (allowing your robot code to drive the robot in Unity) using the network configuration tool included in the installation package. **Simply Navigate to /bin/, run the /bin/SetupLoopback.bat program as administrator**, and wait for the process to complete (you will also need to click enter to exit the application once it's done).
   
   ![](https://git.autodesk.com/BXD/Aardvark/raw/gh-pages/Tutorial%20Photos/LoopBackAdapter.png)

2. **Navigate to your C++ or Java project and run it**. 
   
   ![No](https://git.autodesk.com/BXD/Aardvark/raw/gh-pages/Tutorial%20Photos/FRCCodeA.png)
   If you have properly linked everything, a terminal window should open up. If the loopback adapter was not set up correctly, it will let you know. Note that this program needs to be on in order for driver station-Unity communication to remain established. Also make sure to connect a controller if you have not done so already.
   
   ![](https://git.autodesk.com/BXD/Aardvark/raw/gh-pages/Tutorial%20Photos/FRCCodeB.png)

3. **Start the driver station**, making sure that it is enabled, and in teleop mode when communication is established.

4. Lastly, **start the game itself** (BXD-Synthesis.exe).  If you want to load a different model, resposition your robot, or quit you can access the popup menu by pressing the escape key.

   ![](https://git.autodesk.com/BXD/Aardvark/raw/gh-pages/Tutorial%20Photos/InGame.png)