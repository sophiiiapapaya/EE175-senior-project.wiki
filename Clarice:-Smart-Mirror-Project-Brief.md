# Overview
The smart mirror is one of the sub-projects of Clarice. The purpose of the smart mirror project is to be implemented in the Clarice short (reference: Clarice script: [CLARICE_RoughDraft_1.pdf](https://drive.google.com/file/d/1ZkTDw0Wr8DLYDbV8x4iGqXQw0G9zneJG/view?usp=drive_link). The mirror will be displaying the scenes that are described in the short such as reflections of a man and other context while Clarice is reading or looking at the mirror. 
# Complexity
The complexity will depend on the following factors:
1. Budget of the components and materials:
> 1. Electrical: MCU board, cables and connectors. (programming application and OS should be free of cost)
> 2. Mechanical team will determine the materials for the 2-way mirror, mirror frame, the electrical parts physical wiring, etc. 
2. Project timeline for the EE team which can be estimated by creating a Gantt chart and using Agile tracking method. Timeline for the ME team will need to be further discussed. 
3. Configuration of wireless communication and the ratio of automatic-manual control. 
4. The number of time the mirror will appear/be used in the short would slightly affect the complexity. 
# System description
Figure 1 shows the system block diagram for the smart mirror. 

<img width="495" alt="Screenshot 2024-03-05 at 15 17 21" src="https://github.com/sophiiiapapaya/EE175-senior-project/assets/102562264/9d268b3c-a2bf-437d-b862-f5016ba3f17d">

The smart mirror consists of a two-way mirror which is reflective on one side and semi-transparent on the other. An LCD screen installed right behind the mirror would allow the LCD screen to display anything wanted in a theatrical setting. The display would be hooked up to a Raspberry Pi microcontroller which can be programmed to display any images, videos, or effects wanted by the director. The housing of the mirror would be designed to carry all components and electronics safely while concealing its identity and abilities when the LCD screen is off. The system would be relatively low-powered and can be sufficiently powered with a power bank that can be recharged before a play. Additionally, the mirror would possess WiFi communication; this would allow any stage design technician to control the mirror’s display live during the play.