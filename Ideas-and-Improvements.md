### HV507 replacement
While the power supply is beefy and can handle a lot, HV507 is weak and can’t drive all neons at the same time. So if you want to go full blast, there are multiple possible remedies:
1. Use HV3418 which is pin-to-pin-compatible but literal unobtainium (as of Dec 2025)
2. Redesign f1r HV7620 / HV7224 / HV7022
3. (best) Redesign for Sink driving – this adds challenge to routing the 150V rail but you can use plethora of ICs (HV5122, HV5222, HV5522, HV5523, HV5530, HV5622, HV5623, HV5630) and also use high voltage transistors / mosfets like MMBTA42 (and shift registers) directly. This would also fix the issues with some neons not lighting properly.

### Debugging
Add UART debugging pins

### Assembly
Add mounting notches / mounting holes at the edges of the PCB.