# EXP-2-a-.Obstacle-Detection-System-using-Ultrasonic-Sensor
# Aim:

To design and simulate a distance measurement system using an ultrasonic sensor HC-SR04 interfaced with an Arduino Uno board in Tinkercad.

# Hardware / Software Tools required:
Arduino Uno R3
HC-SR04 Ultrasonic Distance Sensor
Jumper Wires
USB Cable (for simulation purpose in Tinkercad)
# Theory:
The ultrasonic distance sensor (HC-SR04) is a widely used electronic component for non-contact distance measurement. It operates on the principle of echo-ranging, where it emits an ultrasonic pulse and listens for its reflection from an object. The time taken for the echo to return is directly proportional to the distance of the object from the sensor. This sensor has two main pins—Trigger and Echo. The Trigger pin is used to send a short pulse (usually 10 microseconds), and the Echo pin receives the reflected signal. The Arduino microcontroller calculates the time interval between sending and receiving the ultrasonic pulse and converts it into distance using a specific formula. The speed of sound in air is approximately 343 meters per second (or 0.034 cm per microsecond). Since the sound travels to the object and back, the measured time is divided by 2. The formula used is: distance = (duration × 0.034) / 2. The sensor is highly suitable for robotics, object detection, and security systems where accurate distance measurement is crucial. The Arduino Uno serves as the brain of this project and controls the sensor, processes the pulse duration, and outputs the result via the serial monitor. Tinkercad provides a simulation environment where this circuit can be virtually built, connected, and tested. Through this setup, users can analyze how the sensor interacts with different distances, and visualize its output in real-time without requiring physical components. This setup not only helps in understanding sensor interfacing but also enhances coding skills through implementation in the Arduino IDE. It is an ideal beginner project for learning microcontroller and sensor interfacing.

# Circuit Diagram:

<img width="801" height="355" alt="image" src="https://github.com/user-attachments/assets/20fd3157-490a-4c28-b1d9-c1128e40403a" />
# OUTPUT:-

<img width="800" height="361" alt="image" src="https://github.com/user-attachments/assets/c6c57fec-b855-418f-aba6-003ea7ee4576" />

<img width="806" height="363" alt="image" src="https://github.com/user-attachments/assets/187efd87-809f-4191-bf86-025de2763be7" />

<img width="804" height="367" alt="image" src="https://github.com/user-attachments/assets/ee0700da-ec5a-4b7d-82e2-aa11e986b1c8" />

# Procedure:

# Step 1: Set Up the Tinkercad Environment
Log in to Tinkercad: Open Tinkercad in your web browser and log into your account.
Create a New Circuit: In the Tinkercad dashboard, click on “Circuits”, then select “Create New Circuit” to open a new workspace.
# Step 2: Add Components to the Circuit
Arduino Uno: Drag and drop an Arduino Uno R3 board from the components panel onto the workspace.
Ultrasonic Sensor: Search for the HC-SR04 Ultrasonic Distance Sensor and place it on the workspace.
Wires: Use jumper wires to make electrical connections between components.
# Step 3: Connect the Ultrasonic Sensor to the Arduino
Ultrasonic Sensor Pins: o VCC Pin: Connect to 5V pin on the Arduino. o GND Pin: Connect to GND on the Arduino. o Trig Pin: Connect to Digital Pin 3 on the Arduino. o Echo Pin: Connect to Digital Pin 2 on the Arduino.
Wire Connections: o Use the color-coded jumper wires (e.g., red for VCC, black for GND, green for Trig, and blue for Echo) to make it easier to identify connections. Step 4: Write the Arduino Code
Open Code Editor: Click on the “Code” button at the top right and switch to “Text” mode to write the code in C/C++.
# Step 5: Simulate the Circuit
Start Simulation: Click the green “Start Simulation” button at the top of the workspace to run the circuit and code.
Monitor Output: Click the “Serial Monitor” at the bottom to view the live distance values being measured by the sensor in centimeters.
# Step 6: Test and Validate
Change Object Distance: Move the virtual object in front of the ultrasonic sensor and observe changes in distance readings in the serial monitor.
Check Accuracy: Ensure the distance measurements vary correctly based on the object’s position.
# Step 7: Save Your Work
Stop Simulation: Click the “Stop Simulation” button to end the test.
Save Circuit: Click “Save” to store your design and code for future use or presentation.
# Code:
~~~
// ----- Define Ultrasonic Sensor Pins -----
#define echoPin 2   // Echo pin connected to D2
#define trigPin 3   // Trigger pin connected to D3
// ----- Variables -----
long duration;
int distance;
void setup() {
  pinMode(trigPin, OUTPUT);  // Set trigger pin as output
  pinMode(echoPin, INPUT);   // Set echo pin as input
  Serial.begin(9600);        // Start serial communication
}
void loop() {
  // Clear the trigger pin
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  // Send a 10 microsecond pulse to trigger the ultrasonic burst
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  // Measure the time it takes for the echo to return
  duration = pulseIn(echoPin, HIGH);
  // Calculate the distance (speed of sound = 0.034 cm/µs)
  distance = duration * 0.034 / 2;
  // Print distance on Serial Monitor
  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");
  delay(500); // Small delay before next measurement
}
~~~
# Result:

The simulation successfully measured the distance between the ultrasonic sensor HC-SR04 and the object. The real-time distance values were accurately displayed on the serial monitor in centimeters.
