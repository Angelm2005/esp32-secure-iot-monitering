# Software Requirements Document

For

# ESP32 Data Collection and Display Personal Project

Prepared By:  
Angel Madrigal

# Section 1- Introduction

## 1.1 Purpose

	The purpose of this Software Requirements Document (SRD)  is to define requirements for software that captures humidity level and temperature within a controlled space by connecting the sensors to an ESP32 and displaying the numeric values on a small OLED screen.

## 1.2 Scope

	The software being used shall demonstrate the capabilities of an ESP32 while working in tandem with the Arduino IDE in capturing data and displaying it on an OLED screen. This will improve the user's knowledge of how embedded systems function.

## 1.3 Definitions/Acronyms

	

| Acronym | Meaning |
| :---- | :---- |
| SRD | Software Requirements Document |
| SUD | Software Under Development |
| DHT22 | Digital Humidity and Temperature Sensor model 22 |
| OLED | Organic Light-Emitting Diode |

# Section 2 \- Overall Descriptions

## 2.1 Product Perspective (Why this product?)

	This system will help the user practice and expand their knowledge within embedded systems and how to capture and display data gathered from microcontrollers. The ESP32 provides a multitude of characteristics that will assist the user in learning a variety of functions in this project and any other in the future.   

## 2.2 User Characteristics (Just me)

	Users must know about embedded systems and programming in C/C++. Users must have knowledge of connecting sensors to microcontrollers.

## 2.3 Constraints (Budget, time, hardware)

	The budget consists of ESP32, DHT22 sensor, the OLED screen, and must try to complete the project within 2 weeks or less. 

# Section 3 \- Functional Requirements

FR-1: System shall read DHT22 sensor every 5 seconds  
FR-2: System shall display temperature at the center of the OLED screen above the humidity information in the following format: “Temp (℉): XX.X” where XX.X is the temperature rounded to one decimal.  
FR-3: System shall display humidity at the center of the OLED screen below the temperature information in the following format: “Humid %: XX.X” where XX.X is the humidity rounded to one decimal.  
FR-4: System shall validate readings from the DHT22 sensor within acceptable ranges:  
	\- Temperature: \-40℉ to 176℉  
	\- Humidity: 0% to 100%  
FR-5: System shall display “Error reading values” at the center of the OLED screen if DHT22 fails or if there are invalid readings.  
FR-6: System shall print “SSD1306 allocation fails” via Terminal if OLED fails to initialize.  
FR-7: On system boot, the OLED screen shall display “Initializing…” until the first valid data can be obtained from the DHT22 sensor.

# Section 4 \- Non-Functional Requirements

NFR-1: Readings on the OLED screen shall be readable from 1ft away.   
NFR-2: The readings on the OLED screen shall refresh every 5 seconds; the same time cycle that the DHT22 sensor will refresh (FR-1).

# Section 5 \- External Interface Requirements 

## 5.1 Hardware Interfaces 

	The SUD will be created through the Arduino IDE and interact with the ESP32 to gather DHT22 sensor data, and in turn, display it on the OLED screen. The DHT22 sensor and the OLED will both be connected to the ESP32. The DHT22 will connect to pin GPIO 14, while the OLED screen will connect to pins GPIO 21 and 22 on the ESP32 as they are both the I2C pins. Both will be connected at through 3V.

## 5.2 Software Interfaces 

	The SUD will make use of the Arduino library that is used to work with the ESP32 microcontroller. The necessary libraries necessary for the OLED screen that need to be installed on the Arduino IDE are the following: Adafruit\_SSD1306, and Adafruit\_GFX. For the DHT22 to work properly, we will also need the following libraries installed: “DHT Sensor library” by Adafruit, and “Adafruit Unified Sensor” by Adafruit.

## 5.3 Communication Interfaces 

	The OLED screen used communicates with the ESP32 board via I2C protocol, while the DHT22 sensor communicates with the ESP32 via single-wire digital protocol. 

# Section 6\. Appendices \- Risk Analysis

Risk 1: DHT22 Sensor Fails

- Likelihood: Low-Medium  
- Impact: High  
- Mitigation: Implement error detection (FR-5); test with a known, good sensor before implementation 

Risk 2: OLED Initialization Fails

- Likelihood: Low-Medium  
- Impact: High  
- Mitigation: Implement error detection (FR-6); reconfirm correct I2C address for specific OLED screen

Risk 3: Incorrect Wiring 

- Likelihood: Medium  
- Impact: High  
- Mitigation: Cross-check actual pin wiring with pins described in SRD and confirm before uploading new code to ESP32