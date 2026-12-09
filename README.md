# Armani Roblero Mejia | Robotics & AI Portfolio

**Artificial Intelligence Student at Houston Community College**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Robotics](https://img.shields.io/badge/Robotics-2563EB?style=flat-square)
![Artificial Intelligence](https://img.shields.io/badge/Artificial_Intelligence-6D28D9?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-059669?style=flat-square)

## About Me

I'm a first year Artificial Intelligence student at Houston Community College with an interest in robotics, machine learning, and human robot interaction.

Coming into my first semester, I didn't have much experience working with robotics. Over the past four months, I've learned how to assemble a robot, calibrate motors, work with sensors, troubleshoot hardware, and explore ways to integrate artificial intelligence into physical machines.

There were many times when things didn't work as expected, but having to figure out what went wrong was one of the most valuable parts of my experience.

I created this portfolio to document my progress, share the projects I've worked on, and continue building my experience throughout college.

---

## Projects

### 1. PiDog V2 | Robotics Development

<p align="center">
  <img src="Robotics-Portfolio/Image/pidog-1-300.webp" width="250" alt="PiDog robotics platform">
  <img src="Robotics-Portfolio/Image/pidog-2-300.webp" width="250" alt="PiDog hardware configuration">
</p>

The PiDog was my first robotics project using a Raspberry Pi 5. Throughout the semester, I learned how to assemble the robot, calibrate servo motors, work with different sensors, and modify Python code to control its behavior.

I also experimented with local large language models using Ollama to explore how artificial intelligence could improve the way a robot interacts with humans.

#### What I Worked With

* Robot assembly and servo motor calibration
* Raspberry Pi configuration
* Python programming
* Linux and remote access through SSH
* Sensor communication
* Local large language models
* Hardware and software troubleshooting

This project helped me build the foundation I needed before working on more advanced robotics projects.

[**View PiDog Project, Coursework and Documentation**](./Robotics-Portfolio)

---

### 2. ScoutDog | AI Powered Quadruped Robot

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-333333?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-059669?style=flat-square)
![Status](https://img.shields.io/badge/Status-Capstone_Prototype-success?style=flat-square)

**Houston Community College | ITAI 2374**

**Robotics Systems and Applications | Fall 2026**

#### About the Project

For our final robotics project, my teammates Idris, Ibrahim, Esbeide, and I worked on a project called ScoutDog using the SunFounder PiDog and Raspberry Pi 5.

Our original idea was to develop a robot that could measure a person's body temperature without physical contact. During the semester, we explored different sensors, local AI models, and ways to combine artificial intelligence with robotics.

As the project progressed, our focus shifted toward computer vision, human detection, supervised person following, and remote robot control.

My teammate Ibrahim Hasan developed the web dashboard and completed the final build of ScoutDog. Idris Junaid maintains our main project repository, where the final implementation and technical documentation can be found.

The temperature monitoring concept was part of our earlier research and development but was not included in the final version of ScoutDog.

#### Project Features

* Live camera monitoring using OwlSight
* Human and object detection using HuskyLens
* Local AI integration using Ollama
* Supervised person following
* AI assisted patrol
* Web dashboard for remote monitoring and control
* Real time sensor monitoring
* Remote access through SSH
* Browser session security
* Automatic motion safety controls

#### Technologies and Hardware

| Component | Purpose |
| --- | --- |
| Raspberry Pi 5 | Main computing system |
| SunFounder PiDog | Quadruped robotics platform |
| Robot HAT+ 5 | Motor and hardware control |
| HuskyLens | AI visual recognition |
| OwlSight Camera | Live visual monitoring |
| Ultrasonic Sensor | Forward distance measurement |
| Heat Sinks | Passive cooling |
| Python | Robotics programming and backend |
| JavaScript, HTML, CSS | Web dashboard |
| Linux and SSH | System configuration and remote access |
| Ollama | Local artificial intelligence |
| I2C | Sensor and hardware communication |

#### My Contributions and Experience

Throughout the semester, my involvement focused on learning how the robot works, exploring different sensors, troubleshooting problems, and experimenting with artificial intelligence.

* Explored contactless body temperature monitoring using the GY906/MLX90614 infrared sensor.
* Worked with electronic components and sensor connections.
* Gained experience with soldering and wiring.
* Troubleshot hardware and software issues.
* Experimented with local AI models using Ollama.
* Worked with Raspberry Pi, Linux, and SSH.
* Documented my robotics coursework and project experience through this GitHub portfolio.
* Collaborated with my teammates throughout the semester.

One of my favorite parts of this project was getting into the electrical engineering side of robotics. Learning about soldering, connecting wires, and understanding how sensors communicate with the Raspberry Pi gave me experience outside of programming.

#### Team Contributions

As a team, we worked on expanding the capabilities of the original SunFounder PiDog.

Our collective hardware contributions included:

* Adding the HuskyLens AI vision sensor.
* Modifying the robot's head to accommodate the upgraded OwlSight camera.
* Installing heat sinks on the Raspberry Pi for passive cooling.
* Exploring sensor communication and hardware integration.
* Developing ScoutDog from our earlier PiDog project.

Ibrahim Hasan completed the final robot build and developed the Mission Control web dashboard.

Idris Junaid maintains the ScoutDog repository and its project documentation.

Everyone contributed to the project in different ways, and working together allowed us to learn from each other's experience.

[**View Team Collaboration and Attribution**](https://github.com/IdrisJunaidAI/ScoutDog/blob/main/docs/TEAM_COLLABORATION.md)

#### Project Results

According to our team's recorded verification results:

* 195 mocked software tests passed locally and on the Raspberry Pi.
* Manual movement and head controls were demonstrated.
* HuskyLens successfully detected a person category.
* Stationary AI watch was demonstrated using a local AI model.
* Supervised person following was tested.
* The final following test recorded 20 completed forward cycles and 4 completed right turns.

ScoutDog was developed as a supervised robotics prototype. These results do not establish fully autonomous navigation, individual person identification, or complete obstacle avoidance.

[**View Recorded Verification Results**](https://github.com/IdrisJunaidAI/ScoutDog/blob/main/docs/VERIFIED_RESULTS.md)

#### What I Learned

Looking back at the beginning of the semester, it is interesting to see how much I learned in just four months.

There were times when we spent hours trying to figure out why a sensor was not responding or why something was not working correctly. Having to deal with these problems helped me become more comfortable troubleshooting both hardware and software.

Working alongside my teammates also allowed me to learn from their experience. Seeing how Ibrahim brought the final robot and dashboard together showed me how much more there is to learn about robotics and software development.

Coming into college as an Artificial Intelligence student, I did not realize how important electrical engineering was when working with robotics. This project gave me the opportunity to explore that side of technology and understand how hardware and software work together.

One thing I took away from this semester is that there is usually more than one way to solve a problem. Sometimes a problem that seems to be related to the code can actually be caused by a hardware connection or an issue with a sensor.

Moving forward, I want to continue learning about humanoid robotics, autonomous systems, and human robot interaction.

#### Project Team

**Houston Community College | Team 3**

* Armani Roblero Mejia
* Esbeide Ibarra
* Ibrahim Hasan
* Idris Junaid

#### Project Repositories

The complete ScoutDog implementation is available through my teammate Idris's GitHub repository. It includes the source code, web dashboard, hardware configurations, technical reports, testing results, and final project presentation.

[![ScoutDog Repository](https://img.shields.io/badge/GitHub-View_Full_ScoutDog_Project-181717?style=for-the-badge&logo=github)](https://github.com/IdrisJunaidAI/ScoutDog)

Our earlier temperature monitoring research and project documentation can also be found below.

[**View PiDog TempSense AI Project**](https://github.com/IdrisJunaidAI/PiDog-TempSense-AI)

#### Additional Documentation

| Documentation | Description |
| --- | --- |
| [System Architecture](https://github.com/IdrisJunaidAI/ScoutDog/blob/main/docs/ARCHITECTURE.md) | Overview of the system and how its components communicate |
| [Hardware Configuration](https://github.com/IdrisJunaidAI/ScoutDog/blob/main/hardware/CONFIGURATION.md) | Hardware components and sensor integration |
| [Mission Control Dashboard](https://github.com/IdrisJunaidAI/ScoutDog/blob/main/docs/DASHBOARD.md) | Robot controls and monitoring features |
| [Technical Report](https://github.com/IdrisJunaidAI/ScoutDog/blob/main/docs/ScoutDog_Technical_Report.pdf) | Complete technical project documentation |
| [Team Contributions](https://github.com/IdrisJunaidAI/ScoutDog/blob/main/docs/TEAM_COLLABORATION.md) | Team collaboration and project attribution |
| [Verified Results](https://github.com/IdrisJunaidAI/ScoutDog/blob/main/docs/VERIFIED_RESULTS.md) | Software tests and recorded hardware observations |
| [Final Presentation](https://github.com/IdrisJunaidAI/ScoutDog/blob/main/docs/ScoutDog_Presentation.pdf) | Final robotics project presentation |

---

## Technical Experience

The following are areas I have gained experience in through my coursework, personal experimentation, and team projects. I am continuing to develop my knowledge in each of these areas.

### Programming and Artificial Intelligence

* Python Programming
* Linux Command Line
* SSH and Remote Access
* Computer Vision
* Large Language Models (LLMs)
* Ollama
* Human Robot Interaction (HRI)
* Software Troubleshooting

### Hardware and Electrical Engineering

* Raspberry Pi 5
* Robotics Assembly
* Servo Motor Calibration
* Soldering and Electronic Connections
* Sensor Integration
* I2C, GPIO, and PWM Communication
* Hardware Troubleshooting
* Hardware and Software Integration

### Professional Skills

* Team Collaboration
* Critical Thinking
* Problem Solving
* Technical Research
* Independent Learning
* Technical Documentation

---

## Research Interests

I'm interested in exploring how artificial intelligence can be integrated into robotics and used to solve problems outside of the classroom.

* Humanoid Robotics
* Artificial Intelligence and Robotics Integration
* Human Robot Interaction
* Autonomous Robotic Systems
* Machine Learning
* Computer Vision
* Healthcare Robotics

I'm especially interested in learning how robots can interact with humans, understand their surroundings, and potentially assist people in everyday environments.

---

## Future Goals

Being in my first year of college, I know there is still a lot for me to learn. My experience with these projects has made me more interested in robotics, especially humanoid robotics and how artificial intelligence can improve the way humans interact with robots.

I want to gain more experience outside of the classroom through personal projects, internships, and undergraduate research opportunities.

I'm interested in learning from researchers and engineers who have experience in these fields while continuing to develop my own technical skills and ideas.

This portfolio will continue to grow as I take on new projects throughout my education.

---

## Connect With Me

I'm always open to connecting with students, researchers, and professionals who share an interest in artificial intelligence and robotics.

I'm also interested in internship opportunities, undergraduate research, and collaborative projects where I can continue learning and gaining hands on experience.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect_With_Me-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/armani-roblero-mejia-655a26427)

[![GitHub](https://img.shields.io/badge/GitHub-Follow_My_Projects-181717?style=for-the-badge&logo=github)](https://github.com/aarm3-bit)
