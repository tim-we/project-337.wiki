# Ideen


## Spielwelt:

### Hintergrund:

Schwarz. Zufällig verteilte Sterne, dargestellt als (in sinnvollem Rahmen) zufällig große, runde Punkte. Eventuell Transparenter Übergang. 
Bewegung des Hintergrundes sollte nicht mit gleicher Geschwindigkeit erfolgen wie die Bewegung relativ zu anderen Spielern oder Asteroiden, sondern sehr viel langsamer. (Um ein Gefühl dafür zu vermitteln, dass die Sterne weiter entfernt sind als z.b andere Raumschiffe.) 

### Asteroiden
 
Form nach Vorbild von Atari.
Größe variiert: Beispielsweise könnte eine solche Verteilung funktionieren: Die Maximale Größe ist das 10-fache der Standard Größe, die minimale ein Zehntel. Die Wahrscheinlichkeit für die entsprechenden Größen erfolgt nach der Gaußschen Normalverteilung. Sodass die Normal-großen Asteroiden am wahrscheinlichsten sind und die extreme sehr unwahrscheinlich. Die Hitpoints der Asteroiden sind proportional zu der Größe.
Betreffend der Geschwindigkeit könnte ein ähnliche Mechanik Sinnvoll sein. Wobei sich aber auch ein anti-proportionales Verhalten relativ zu der Größe anbietet.       

Asteroiden mit Powerups:
Möglichkeit in betracht ziehen, eine spezielle Klasse von Asteroiden einzuführen, welche bei Zerstörung definitiv Powerups hinterlassen. Diese könnten durch eine farbliche Füllung hervorgehoben werden. Desweiteren sollten sie mehr Hitpoints haben. (Dies könnte zu der Spieldynamik beitragen, da dann mehrere Spieler eventuell um einen Asteroiden Kämpfen werden.)

Anzahl der Asteroiden: 
Diese Anzahl könnte entweder ebenfalls zufällig sein, oder aber so gewählt sein, dass in Bezug auf die verschiedenen Größen und somit Hitpoints der Asteroiden immer die gleiche Summe von Hitpoints vorhanden ist. 

Spawnen der Asteroiden:
Hauptsache der Spieler sieht sie nicht Spawnen. Sie sollten also von "außen" kommen.  

Verhalten unter Beschuss:
Das treffen von Asteroiden bremst (beschleunigt sie invers zur Schussrichtung) sie "anti-quadratisch" zur Größe und proportional zur Feuerkraft ab.

Verhalten bei Kollision: Siehe Kollisionssystem  
 

## Spielmechanik

### Kollisionsmechanik 

Kollidieren zwei beliebige "feste Objekte" (Raumschiffen, Asteroiden) so greift die folgende Mechanik: 
Aus der Relativgeschwindigkeit der Objekte wird ein Kollisionsschaden errechnet. (Differenz Geschwindigkeit)^2*(Summe der Hitpoints der Objekte)*Gewichtungsfaktor. Dieser Schaden wird beiden Objekten abgezogen, wobei jedem Objekt höchstens so viel Schaden zugefügt werden kann wie das andere Hitpoints hat.

Bewegung der Objekte nach der Kollision. (Das kommt später, ist mir gerade zu kompliziert)


### Schießen

Die Standard-Bewaffnung ist eine "einfache MG", die sich an dem Atari-Vorbild orientiert. Allerdings ist es erwünschenswert ein Dauerfeuer zu unterbinden. Dies könnte umgesetzt werden in dem bei Dauerfeuer ein Cooldown nötig wird.       
 