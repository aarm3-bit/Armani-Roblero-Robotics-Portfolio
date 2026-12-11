# Armani Roblero Mejia

**AI student at Houston Community College**

I like the moment when a robot moves the way I expected it to. On my first Raspberry Pi robot, getting there meant calibrating servos, debugging Python over SSH, and checking sensor connections. That work is what drew me to robotics, embedded systems, and applied AI.

[LinkedIn](https://www.linkedin.com/in/armani-roblero-mejia-655a26427) · [GitHub](https://github.com/aarm3-bit)

## Skills

- **Robotics and hardware** — Raspberry Pi 5, SunFounder PiDog V2, servo calibration, sensor wiring, I²C
- **Software and debugging** — Python, Linux, SSH
- **Vision and local AI** — OpenCV, Ollama

## ScoutDog

ScoutDog was our final project for ITAI 2374, Robotics Systems and Applications. We started the semester exploring temperature sensing and later shifted the capstone toward remote driving, live video, and supervised person following. The prototype ran on a Raspberry Pi 5 and used an OwlSight camera for live video and HUSKYLENS for person detection.

**My work.** I explored sensor options, troubleshot hardware and software, experimented with local models in Ollama, and documented my work in this portfolio. Ibrahim Hasan completed the final robot build and developed the Mission Control dashboard. Idris Junaid maintains the project repository.

**Team results.** The team logged 20 completed forward cycles and four completed right curves in a supervised following run. The project also recorded 195 passing mocked software tests on both the development machine and the Raspberry Pi.

[ScoutDog project](https://github.com/IdrisJunaidAI/ScoutDog) · [Test results](https://github.com/IdrisJunaidAI/ScoutDog/blob/main/docs/VERIFIED_RESULTS.md) · [Team credits](https://github.com/IdrisJunaidAI/ScoutDog/blob/main/docs/TEAM_COLLABORATION.md)

## PiDog TempSense AI

Before ScoutDog, our team wanted to see whether an infrared sensor could take a surface temperature reading without touching the target. We used a GY906/MLX90614 module and a Raspberry Pi. I worked with the sensor connections and gained hands-on experience with soldering, wiring, and troubleshooting.

**What we observed.** The team documented a direct I²C read from the sensor and recorded changing surface temperature readings. The test shows that the Pi could communicate with the module and collect readings. Full integration on the robot remained a separate step. Idris maintains the TempSense repository and its experiment notes.

**Team 3 · Houston Community College**

- Armani Roblero Mejia
- Esbeide Ibarra
- Ibrahim Hasan
- Idris Junaid

[TempSense project](https://github.com/IdrisJunaidAI/PiDog-TempSense-AI) · [Sensor test evidence](https://github.com/IdrisJunaidAI/PiDog-TempSense-AI/blob/main/docs/EXPERIMENTAL_TEMPERATURE_EVIDENCE.md) · [Team credits](https://github.com/IdrisJunaidAI/PiDog-TempSense-AI/blob/main/docs/TEAM_COLLABORATION.md)

## PiDog V2 Labs

This was my first robotics build. I went from assembling the PiDog to configuring the Raspberry Pi and running Python on the robot over SSH.

- Assembled the robot and calibrated its servos.
- Worked with the PiDog's onboard sensors and Python examples.
- Used the labs to explore how camera-based tracking and robot movement work on the same platform.
- Experimented with local language models in Ollama to see how they might fit into human–robot interaction.

<p>
  <img src="Robotics-Portfolio/Image/pidog-1-300.webp" width="240" alt="PiDog V2 robotics platform">
  <img src="Robotics-Portfolio/Image/pidog-2-300.webp" width="240" alt="PiDog V2 hardware configuration">
</p>

[Lab notes and build photos](./Robotics-Portfolio)

## What I want to learn next

I'm interested in making robots that can sense what's around them and behave predictably. I want to get better at bringing up sensors, testing perception on real hardware, and documenting how a robot behaves when conditions change.
