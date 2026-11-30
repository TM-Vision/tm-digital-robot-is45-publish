## TM Digital Robot Extension for NVIDIA Omniverse Isaac Sim 4.5

## Introduction

TM Digital Robot Extension is a simulation tool that enables developers to control virtual robots using TMSimulation(TMflow). It simplifies robot motion and vision application learning in Isaac Sim's virtual environment, eliminating the need for a physical robot. Pre-built Motion and Vision interfaces handle complex communication between TMRobot and Isaac Sim, streamlining integration tasks.

![](images/sample.png)

## Release Notes

Refer to the [Release Notes](RELEASE_NOTES.md) for details.

## Development Prerequisites

- Basic knowledge of **TMflow programming**.
- Basic experience of **Python programming**.
- Familiarity with **Isaac Sim** – it’s helpful to go through the tutorials before using the TM Digital Robot Extension. Start with `4.5.0/introduction/quickstart_isaacsim.html` in the [Isaac Sim 4.5.0 offline docs](#references).

## Setup Prerequisites

- TM Simulator(TMflow) 2.22 installed on Windows 10
- Python 3.10 installed on the PC running Isaac Sim
- Visual Studio Code and Git installed on the PC running Isaac Sim
- Ensure the PC running Isaac Sim and TM Simulator are on the same network and using a **wired connection**. A wireless connection is not recommended due to potential instability and delays.

**Notes**:

- TM Simulator runs on Windows 10 only
- Isaac Sim runs on Windows or ubuntu, and requires a GPU. Ensure your system meets the Hardware Requirements (`4.5.0/installation/requirements.html` in the [Isaac Sim 4.5.0 offline docs](#references)). The level of "Good" is highly recommended.

## Setup Guide

The TM Digital Robot Extension for Isaac Sim requires the following steps:

- Step1: Install Isaac Sim 4.5
    - [For Windows](./docs/INSTALL_WINDOWS_ISAACSIM.md)
    - [For Ubuntu](./docs/INSTALL_UBUNTU_ISAACSIM.md)
- Step2: Setup Source Code
    - [For Windows](./docs/INSTALL_WINDOWS_CODE.md)
    - [For Ubuntu](./docs/INSTALL_UBUNTU_CODE.md)
- [Step3: Install Extension](./docs/INSTALL_EXTENSION.md)
- [Step4: Setup TM Simulator](./docs/SETUP_TMSIMULATOR.md)

## Play with Sample Cases

Run the sample cases to know how simulation works and usage with TM Digital Robot Extension.:

- [Case 1: Motion Synchronization](./docs/CASE01.md)
- [Case 2: Digital I/O with Surface Gripper](./docs/CASE02.md)
- [Case 3: Collaboration accessories](./docs/CASE03.md)
- [Case 4: FOV Settings of External Camera](./docs/CASE04.md)
- [Case 5: Understanding Scene Creation and Switching](./docs/CASE05.md)
- [Case 6: Example of Prismatic Joint Gripper](./docs/CASE06.md)

## Troubleshooting

If you encounter issues installing Isaac Sim, refer to the official docs below for more information.

- Startup issues: Isaac Sim 4.5 Known Issues (`4.5.0/overview/known_issues.html` in the [Isaac Sim 4.5.0 offline docs](#references)).

## References

- [Isaac Sim 4.5.0 Docs (zip, 878 MB)](https://github.com/TM-Vision/tm-digital-robot-is45-publish/raw/main/docs/Isaac-Sim-Docs_4.5.0.zip): NVIDIA no longer hosts the 4.5.0 docs online. Unzip the file and open `4.5.0/index.html` in a browser. The pages referenced in this guide are under that `4.5.0/` folder.

    After you open `4.5.0/index.html`, the Isaac Sim 4.5.0 documentation appears as shown below:

    ![](images/isaac_sim_4.5.0_offline_docs.png)
