# grundlagen_informatik_1-uebung6
tasks for learning the language "Python"

Aufgabe 1

Schreiben Sie eine Funktion, die eine Tabelle des 
Einmaleins auf dem Bildschirm ausgibt!
Die Zeilen- und Spalten sollen dabei mit ihrer Nummer 
beschriftet werden und in den jeweiligen Zellen der 
Tabelle soll das Ergebnis der Multiplikation der 
jeweiligen Zeilen mit der Spaltennummer eingetragen 
werden.
Der Funktion ist als Parameter die Zahl zu übergeben, 
bis zu der das “Einmaleins” berechnet werden soll. Sie 
können hierbei davon ausgehen, dass keine Werte 
größer als 25 eingegeben werden.

Aufgabe 2

Schreiben Sie je eine Funktion, die ein Dreieck wie angegeben auf den Bildschirm zeichnet! 
Funktionsargument sei jeweils die Höhe des Dreiecks (= Anzahl der Zeilen).

<img width="365" height="131" alt="image" src="https://github.com/user-attachments/assets/c2a9f3a1-d6d5-460a-a8aa-d0eee6855acd" />


#Code_________________________________________-

#___________Aufgabe1____________________________
def einmaleins (zahl):
    i=1
    j=1
    print ("  |",end="")
    while i<zahl:
        print (f" {i:2d}|",end="")
        i=i+1
    print (f" {i:2d}|")
    i=1
    print ("--+",end="")
    while i<zahl:
        print (f"---+",end="")
        i=i+1
    print (f"---+")
    i=1
    while i<=zahl:
        print (f"{i:2d}|",end="")
        while j<zahl:
            ergebnis=i*j
            print (f"{ergebnis:3d}|",end="")
            j=j+1
        ergebnis=i*j    
        print (f"{ergebnis:3d}|")    
        i=i+1
        j=1
#Musterlösung enthält eine Variable "zeile" initialisiert mit zeile="" bei jeder Zeilenerzeugung
#Jede spalte macht zeile=zeile+f"{i*j:3d}"
#abschluss mit print(zeile)
#___________Aufgabe2____________________________
def multipledreiecke_v1 (hoehe):
    i=1
    zeile=""
    while i<=hoehe:
        zeile=zeile+f"{i}"
        print (zeile)
        i=i+1
def multipledreiecke_v2 (hoehe):
    i=1
    zeile=""
    while i<=hoehe:
        j=1
        mitte=""
        while j<=(i*2-1):
            mitte=mitte+f"{j}"
            j=j+1
        zeile=" "*(hoehe-i)+mitte+" "*(hoehe-i)
        print (zeile)
        i=i+1
def multipledreiecke_v3 (hoehe):
    i=1
    zeile=""
    while i<=hoehe:
        j=1
        mitte1=""
        mitte2=""
        while j<=i:
            mitte1=mitte1+f" {j}"
            j=j+1
        j=j-1
        while j>1:
            j=j-1
            mitte2=mitte2+f" {j}"
        zeile="  "*(hoehe-i)+mitte1+mitte2
        print (zeile)
        i=i+1
def multipledreiecke_v4 (hoehe):
    i=1
    j=1
    zeile=""
    while i<=hoehe:
        j=i
        mitte1=""
        mitte2=""
        while j>=1:
            mitte1=mitte1+f"{j}"
            j=j-1
        j=j+1
        while j<=(i-1):
            j=j+1
            mitte2=mitte2+f"{j}"
        zeile=" "*(hoehe-i)+mitte1+mitte2
        print (zeile)
        i=i+1
#Dreiecke 5 und 6 sind Hausaufgabe
def multipledreiecke_v5 (hoehe):
    i=1
    j=1
    zeile=""
    while i<=hoehe:
        pass
#Dreiecke ende
#Aufgabe 3
#Hausaufgabe --> nutze nur eine Schleife / erledigt :)
import time
def thefinalcountdown (minuten,sekunden):
    while minuten >= 0:
        while sekunden >= 0:
            print(f"{minuten:02d}:{sekunden:02d}")
            print ("\a",end="")#Systemsound "beep"
            time.sleep(1)
            sekunden = sekunden-1
        if minuten>0:
            sekunden=59
        minuten=minuten-1
    print("FrohesNeues!")
def thefinalcountdown_eineschleife (minuten,sekunden):
    j=sekunden+minuten*60
    while j >= 0:
        print(f"{j//60}:{j%60}")
        print ("\a",end="")#Systemsound "beep"
        time.sleep(1)
        j=j-1
    print("FrohesNeues!")
#Aufgabe 4
def saegezahn (zaehnezahl,zahnhoehe):
    i=1
    while i<=zahnhoehe:
        j=1
        while j<=zaehnezahl:
            print(" "*(zahnhoehe-i)+"/"+" "*(i-1)+"|",end="")
            j=j+1
        print ()
        i=i+1
def saegezahn_modulo (zaehnezahl,zahnhoehe):
    i=1
    while i<=zahnhoehe:
        j=1
        while j<=zaehnezahl:
            print(" "*(zahnhoehe-i)+f"{i%j}"+" "*(i-1)+"|",end="")
            j=j+1
        print ()
        i=i+1
