[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/1UP59GJr)
MQTT Publish–Subscribe System using Node-RED
Smart Campus Monitoring
1 Objective

The objective of this experiment is to design and implement a publish–subscribe system using Node-RED and an MQTT message broker.
The system demonstrates:

Multiple publishers

A wildcard subscriber

Live dashboard visualization

MQTT Quality of Service (QoS) and retained messages

2️ System Description

This project simulates a Smart Campus Environment Monitoring System where environmental data is published and visualized in real time.

Sensors Simulated

Classroom Temperature Sensor

Laboratory Humidity Sensor

System Status Publisher (Online/Offline)

All data is exchanged using the MQTT publish–subscribe model.

3️ MQTT Topic Structure
Purpose	Topic
Temperature data	campus/classroom/temperature
Humidity data	campus/lab/humidity
System status	campus/status
Wildcard subscription	campus/+/+

The wildcard topic allows a single subscriber to receive messages from all sensor topics.

4️ Publishers

The following publishers are implemented using Node-RED Inject nodes:

Temperature Publisher

Publishes numeric temperature values (°C)

Topic: campus/classroom/temperature

Humidity Publisher

Publishes numeric humidity values (%)

Topic: campus/lab/humidity

Status Publisher

Publishes system status messages

Topic: campus/status

5️ Subscriber

A single MQTT subscriber is configured using the wildcard topic:

campus/+/+

This subscriber receives messages from:

Temperature sensor

Humidity sensor

Status publisher

A switch node is used to route messages based on topic name to appropriate dashboard widgets.

6️ Dashboard Visualization

A live dashboard is created using Node-RED Dashboard nodes with the following components:

Widget	Description
Temperature Gauge	Displays classroom temperature in °C
Humidity Line Chart	Displays humidity variation over time
Status Text	Displays system online/offline status

Dashboard URL:

http://localhost:1880/ui
7️ MQTT QoS and Retained Messages
Quality of Service (QoS)

QoS 1 is used for temperature and humidity data
→ Ensures messages are delivered at least once

QoS 0 is used for status messages
→ Best-effort delivery

Retained Messages

Retained messages are enabled for sensor data

New subscribers receive the last published value immediately

8️ Files Included in Repository
File / Folder	Description
flows.json	Exported Node-RED flow
screenshots/flow.png	Screenshot of final Node-RED flow
screenshots/dashboard.png	Dashboard visualization screenshot
screenshots/debug-log.png	MQTT message log screenshot
logs/mqtt-log.txt	Text log of MQTT messages
video/demo.mp4	Video demonstration of the system
9️ How to Run the Project

Start the MQTT broker

Run Node-RED:

node-red

Import flows.json into Node-RED

Deploy the flow

Open the dashboard:

http://localhost:1880/ui
10 Video Demonstration

The video demonstration explains:

Publisher and subscriber roles

Wildcard topic usage

Dashboard functionality

Difference between QoS and retained messages