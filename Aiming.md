## Description of this page ## 
This page is for those that are intending to use the Adafruit AMG8833 thermal camera in this project. We will be covering library installations as well as the code itself.
## Assembly ##
You can take a look at the wiring provided by Adafruit.
Ensure that wiring is proper (https://learn.adafruit.com/adafruit-amg8833-8x8-thermal-camera-sensor/raspberry-pi-thermal-camera)

## Integration of Python Library ## 
Ensure that git is installed on your Rpi

        sudo apt-get install git

We are going to git clone the AMG88xx adafruit library

        git clone https://github.com/adafruit/Adafruit_AMG88xx_python .git
Now we need to run and install the setup.py file

        sudo pip3 install setup.py
## Configuration of library ##
To verify that sensor is plugged correctly,
```bash
sudo i2cdetect -y 1
```
You should see that it is connected to the bus 0x69
Let us change the baudrate so that the rpi can communicate with the sensor
```
sudo nano /boot/config.txt
```
Ensure that the following is present:
```
dtparam=i2c_arm=on,i2c_arm_baudrate=400000
```
Now reboot the pi
```
reboot
```
Now we have the AMG88xx module installed and loaded. With this, we can go ahead and copy-paste the Aiming.py file in our repository.

## The Aiming Script ##
Aiming script is located in `finalised/Aimingwifcoms.py`.

Aimingwifcoms.py should be initialised before we start the autonomous navigation scripts. The Aiming.py script will be loaded onto the Rpi itself and will be communicating with the computer that later runs the navigation script.

```python
import RPi.GPIO as GPIO
import sys
import os.path
sys.path.append(os.path.join(os.path.dirname(__file__),'..')) # this is done for the AMG88xx folder (you may have to rewrite this to include the path of your AMG file)
from Adafruit_AMG88xx import Adafruit_AMG88xx
from time import sleep
import time
import numpy as np
from pprint import pprint
import Stepper_Test as stepper
import shoot1 as shooter
import shooter_talker as st
import rclpy 

detected = False
rclpy.init(args=None)
shootertk = st.Shooter("Stop moving")



def main_temp():
    sensor = Adafruit_AMG88xx()

    sleep(0.1)
    global detected

# preallocating variables
    norm_pix = []
    cal_vec = []
    kk = 0
    cal_size = 10 # size of calibration
    cal_pix = []
    time_prev = time.time() # time for analyzing time between plot updates
    
    shooting_threshold = 40
    detected_threshold = 30  #Threshold temperature (when a value is significantly higher than the rest)
    plt.ion()
    max_temp = 0
    for x in range(5):
                # calibration procedure #
        if kk==0:
            print("Sensor should have clear path to calibrate against environment")
        norm_pix = sensor.readPixels() # read pixels
        
        print(np.reshape(norm_pix,(8,8)))
            
        max_temp = np.amax(norm_pix) #Finding max temperature in the array
        
        index = np.where(norm_pix==max_temp) #Finding the array index
        print("Array is:",index)
        print("First element of Array:",index[0][0])
        index = np.int(index[0][0])
        range_left,range_right,range_bottom = np.array([0,1,2,8,9,10,16,17,18,24,25,26,32,33,34,40,41,42,48,49,50,56,57,58]),np.array([5,6,7,13,14,15,21,22,23,29,30,31,37,38,39,45,46,47,53,54,55,61,62,63]),np.array([3,4,11,12]) #Making ranges 
                
        print(index)
        print(max_temp)
        range_acceptable = np.array([18,19,20,21,26,27,28,29]) #Smack Center of Array
             
        if  max_temp>=detected_threshold:
            if detected == False: 
                rclpy.spin_once(shootertk)
                detected = True
          
            if np.any(index in range_acceptable):
                print("In the middle/ On target")
                shootertk.string1 = "stop"
                rclpy.spin_once(shootertk)

                if max_temp <= shooting_threshold:
                	shootertk.string1 = "forward"
                	rclpy.spin_once(shootertk)
                	break
                else:
                    shootertk.string1 = "stop"
                    rclpy.spin_once(shootertk)
                    shooter.main()
                    shootertk.string1 = "Continue moving"
                    rclpy.spin_once(shootertk)
                    shootertk.destroy_node()
                    rclpy.shutdown()
                    return "Finished Shooting"


            elif np.any(index in range_bottom):
                shootertk.string1 = "stop"
                rclpy.spin_once(shootertk)
                print("Aiming Higher")
                stepper.step(-2)  
                
            elif np.any(index in range_left):
                print("Aiming more to Left")
                shootertk.string1 = "left"
                rclpy.spin_once(shootertk)
                
            elif np.any(index in range_right):
                print("Aiming more to Right")
                shootertk.string1 = "right"
                rclpy.spin_once(shootertk)
                
            elif not(index):
                print("Empty Index")
                continue
            
            else:
            	 if max_temp <= shooting_threshold:
                	shootertk.string1 = "forward"
                	rclpy.spin_once(shootertk)
             		break
                print("Slightly High But Shooting")
                shootertk.string1 = "stop"
                rclpy.spin_once(shootertk)
                shooter.main()  
                shootertk.string1 = "Continue moving"
                rclpy.spin_once(shootertk)
                return "Finished Shooting"
                
        time.sleep(1) #Delay for 2 seconds
        cal_pix = [] 
       
while(1):
    condition = main_temp()
    if condition == "Finished Shooting":
        print("Finished Shooting!!!")
        break
```












