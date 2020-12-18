# This is only for the devs to create a new Release

### 1.Neues [Release](https://github.com/RFD-FHEM/SIGNALDuino/releases) erstellen 
![image](https://user-images.githubusercontent.com/7968127/102145478-99557400-3e67-11eb-9a35-74e7fb65483d.png)

### 2. Name des Tags, Branch und Release Bezeichnung angeben:
Tagname: <version>[-dev+<date>]  wird in FHEM 1:1 als Version angezeigt
Release title: Release <version> oder Tagname wenn es ein prerelease ist
Release description: Änderungen seit dem letzten nicht preview Release.

![image](https://user-images.githubusercontent.com/7968127/102145589-cb66d600-3e67-11eb-8398-bbd1c5e001b1.png)

### 3. Entwurf öffnen 
![image](https://user-images.githubusercontent.com/7968127/102146363-1503f080-3e69-11eb-9701-18d3a3eb5288.png)

### 4.Release fertigstellen. Für nicht finale Versionen mit Datumsangabe prerelease auswählen und speichern:

![image](https://user-images.githubusercontent.com/7968127/102146438-35cc4600-3e69-11eb-9c54-b6dfc85f6f17.png)

### 5. Anschließend werden die Firmware Dateien compiliert und in dem Release abgelegt. Das dauert ca. 2 Minuten.
Der Status kann unter Actions nachgesehen werden

![image](https://user-images.githubusercontent.com/7968127/102196496-45c34480-3ec0-11eb-88af-03b2b3704f18.png)

### 6. Das fertige Release beinhaltet dann sowohl den sourcecode als auch die Firmwareversionen zum angegebenen commit

