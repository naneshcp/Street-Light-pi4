# Experiment 3 : Automatic Street Light Control Using Raspberry Pi 4 and LDR
## Name: Naneshvaran C
## Reg No: 212224110038
# Aim
To design and simulate an automatic street light control system using Raspberry Pi 4 and a Light Dependent Resistor (LDR), which automatically switches the street light ON or OFF based on the surrounding light intensity.
# Components Required
1. Raspberry Pi 4 Model B
2. Light Dependent Resistor (LDR)
3. MCP3008 Analog-to-Digital Converter (ADC)
4. LED
5. 10kΩ resistor
6. 220Ω resistor
7. Breadboard
8. Connecting wires
9. Raspberry Pi simulation environment
# Theory
An automatic street light control system is an embedded system that controls street lights based on the intensity of surrounding light. It helps reduce energy consumption by automatically switching lights ON during nighttime and OFF during daytime.

A Light Dependent Resistor (LDR) is a light-sensitive electronic component whose resistance changes according to the intensity of light falling on its surface.
- Bright condition: When light intensity increases, the resistance of the LDR decreases.
- Dark condition: When light intensity decreases, the resistance of the LDR increases.
In this experiment, Raspberry Pi 4 acts as the main controller. The LDR senses the surrounding light intensity, and the corresponding analog voltage is converted into a digital value using an MCP3008 ADC.

The Raspberry Pi processes the digital sensor value using a Python program and compares it with a predefined threshold value. Based on this comparison, the LED representing the street light is switched ON or OFF.

Raspberry Pi 4 does not have an inbuilt analog input pin. Therefore, an external ADC such as MCP3008 is required to read the analog output of the LDR.
The working principle of the automatic street light system is based on the variation of LDR resistance with light intensity.
1. The LDR continuously senses the surrounding light intensity.
2. The LDR and a 10kΩ resistor form a voltage divider circuit.
3. The voltage divider output is connected to the MCP3008 ADC.
4. The ADC converts the analog voltage into a digital value.
5. Raspberry Pi receives the digital value through SPI communication.
6. The Python program compares the sensor reading with a predefined threshold.
The street light operates according to the following conditions:
*Environmental condition	 LDR resistance	   LED status*

Bright light (Daytime)	  Low	              OFF

Low light (Evening)	    Increasing	      Depends on threshold

Darkness (Nighttime)	    High	            ON
<img width="1196" height="860" alt="ChatGPT Image Dec 7, 2026, 01_02_10 PM" src="https://github.com/user-attachments/assets/c049a486-4cdd-446e-9fc8-b1fb6f141ab5" />
# Procedure
Step 1: Create the simulation
1. Open the Raspberry Pi simulation environment.
2. Create a new Raspberry Pi 4 project.
3. Place the Raspberry Pi 4 board in the simulation workspace.
   
Step 2: Interface the LDR
1. Place an LDR in the simulation workspace.
2. Connect the LDR and 10kΩ resistor to form a voltage divider.
3. Connect the voltage divider output to channel CH0 of the MCP3008 ADC.
4. Connect the MCP3008 ADC to Raspberry Pi 4 using SPI communication.
   
Step 3: Interface the LED
1. Place an LED in the circuit.
2. Connect the LED anode to GPIO 17 through a 220Ω resistor.
3. Connect the LED cathode to GND.
4. The LED represents the street light.
   
Step 4: Write the Python program
1. Import the required Python libraries.
2. Initialize SPI communication for the MCP3008 ADC.
3. Configure GPIO 17 as an output pin.
4. Read the LDR sensor value through the ADC.
5. Define a threshold value for light intensity.
6. Use conditional statements to compare the sensor reading with the threshold.
7. Switch ON the LED when the surrounding light intensity is below the threshold.
8. Switch OFF the LED when the surrounding light intensity is above the threshold.
9. Use a time delay to continuously monitor the sensor readings.
    
Step 5: Execute the simulation
1. Run the Python program.
2. Observe the LDR sensor reading under bright-light conditions.
3. Verify that the LED remains OFF.
4. Reduce the light intensity falling on the LDR.
5. Observe the change in sensor readings.
6. Verify that the LED switches ON under dark conditions.
7. Increase the light intensity and verify that the LED switches OFF.
   
Step 6: Verify the output
1. Test the circuit under different light conditions.
2. Observe the sensor readings.
3. Check the automatic switching operation.
4. Verify the correct operation of the LED based on the threshold value.

# Output
## Python code
```
import RPi.GPIO as GPIO
import spidev
import time

LED = 17
THRESHOLD = 500

GPIO.setmode(GPIO.BCM)
GPIO.setup(LED, GPIO.OUT)

spi = spidev.SpiDev()
spi.open(0, 0)
spi.max_speed_hz = 1350000

def read_adc(channel):
    adc = spi.xfer2([1, (8 + channel) << 4, 0])
    return ((adc[1] & 3) << 8) + adc[2]

try:
    while True:
        light = read_adc(0)

        if light < THRESHOLD:
            GPIO.output(LED, GPIO.HIGH)
            print("LDR:", light, "| Street Light ON")
        else:
            GPIO.output(LED, GPIO.LOW)
            print("LDR:", light, "| Street Light OFF")

        time.sleep(1)

except KeyboardInterrupt:
    pass

finally:
    GPIO.cleanup()
    spi.close()
```
## Circuit Connection
<img width="926" height="677" alt="image" src="https://github.com/user-attachments/assets/c44db500-9815-4140-9ef3-69b2de11a981" />

## Code Execution Output

<img width="490" height="569" alt="Screenshot 2026-12-08 083635" src="https://github.com/user-attachments/assets/20969eb5-5bdb-4f64-8223-fa4fb802fcd7" />



# Result
The automatic street light control system was successfully designed and simulated using Raspberry Pi 4 and an LDR sensor. The system detected the surrounding light intensity and automatically switched the LED ON under dark conditions and OFF under bright conditions using threshold-based control.
