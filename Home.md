# Simulator:
* MOVLW, ADDLW, SUBLW **6**
* CALL, GOTO (vereinfacht, ohne Rücksicht auf PCLATH)**2**
* MOVWF, MOVF, SUBWF (nur direkte Adressierung, aber mit d-Bit Auswert.)**3**
* DCFSZ, INCFSZ, RLF RRF (nur direkte Adressierung, aber mit d-Bit Auswert.)**3**
* BSF, BCF, BTFSC, BTFSS (direkt und indirekt Adressierung) **4**
* Bytebefehle, (direkte und indirekte Adressierung) **4**
* Timerfunktion ohne Berücksichtigung der Bits **2**
* Interrupt für Timer 0	**4**
* Sleep	**3**
* Interrupt für INT (RB0) **3**
* Interrupt für RB4-RB7 **3**
* /O Ausgangslatch (Wirkung TRIS-Register auf Ausgangstreiber) 	**3**
	
# GUI:
* Breakpoints 	
* I/O-Pins per Maus auswählen (Toggle-Funktion) **4**
* Markieren des aktuellen (nächsten) Befehls im LST-Fenster **2**
* Fenster für LST, SFR und GPR **1**
* Visualisierung des Stacks **2**
* Frei wählbare Quarzfrequenz (im Zusammenhang mit dem Laufzeitzähler) **3**
* Doku	**4**
* RUN, LOAD, STEP, RESET
* Darstellung der Register und deren Inhalte

# Links:
* [Themenblatt](https://moodle.dhbw.de/pluginfile.php/134331/mod_resource/content/2/Themenblatt_Simulator_20200421.pdf)
* [Was gehört zur Doku](https://moodle.dhbw.de/pluginfile.php/134332/mod_resource/content/2/Doku_Simulator_20200604.pdf)

# ToDo:	
* ## Aufsplitten im Binärcode und LST einlesen bis 12.04


