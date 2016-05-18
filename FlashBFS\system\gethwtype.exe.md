``````````````shell
usage: gethwtype [-h] [-v]
       -h   Help, show this text
       -v   verbose, show additional info

Identifies FLIR hardware that this utility runs on
Shows hardware as: <type><subtype>
Known hardwares:
A1A- A-Cam S, AHCO AND SB0401 9 Hz detector
A1B- A-Cam S, AHCO AND SB0401 30 Hz detector
A2A- A-Cam R, AHCO AND SB0401 9 Hz detector
A2B- A-Cam R, AHCO AND SB0401 30 Hz detector
A3A- A-Cam S, AHCO AND SB0601 9 Hz detector
A3B- A-Cam S, AHCO AND SB0601 30 Hz detector
A4A- A-Cam R, AHCO AND SB0601 9 Hz detector
A4B- A-Cam R, AHCO AND SB0601 30 Hz detector
A5A- A-Cam S, AHCO3 AND SB0601 9 Hz detector
A5B- A-Cam S, AHCO3 AND SB0601 30 Hz detector
Bx - Flir ONE
P1A- P-Cam,   BACP rev 07
P1B- P-Cam,   BACP rev >=08, UIP rev 03/04
P1C- P-Cam,   BACP rev >=08, UIP rev>=05
P2 - P-Cam,   BACP2
G1 - GF
R1 - A2 camera
T1 - PT camera
F1 - Liston camera
F2 - Erla camera
S1 - SART camera
Z1 - ZOCO camera
Z2 - IVCO or ZOCO_BLUE camera
Z3 - ASCO camera
Y1 - T-MkII (Ylva) camera
Y2 - Thea camera
H1 - Fire camera
Qx - unknown HW
``````````````

Output from a Flir E4
``````````````shell
\FlashBFS\system>gethwtype -v
Z3
mainboard:-, det_board:-
``````````````