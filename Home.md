Welcome to the DrugsOrDie wiki!
## Daten der Patien.
*  **PatientenID** 
***

*  PLZ :int
*  _Wohnort_ :string
*  Straße :string
*  Name :string
*  Vorname :string
*  Gerbursttag :
*  Geschlecht
*  Telefon
*  Vorekranugen
*  Letzterbekanterstatus
*  Alergien
*  nächster Besuch
*  _Kostengesamt_
*  _Patienbesuche_gesamt_
*  _letzter_patientenbesuch_
*  _Liste_Patientenbesuche_

## Patienbesuch Forms 
* **PatientenbesuchsID**
* PatientenID
***

* Zeitstempel;
* Einliferungs-Staus-> cABCDE Problem
* GrundDesBesuches
* Symtome Liste
* _Behndlung Vorort Liste_
* _Behandlung Ambulant Liste_
* _MAtrialverbauch Liste_
* Dauer de Besuches
* Kosten

## Behandlungsliste:
* **BehandlungsID**
* PatientenbesuchsID
* MedikamentenID
***
* ambulant/vorort
* String behandlung
* Benutzung pro Tag
* Dauer
* Anzahl Medikamente

## Medikamentenliste:
* **MedikamentenID**
***

* Bezeichnung 
* Kosten pro Verschreibung
* Anzahl_maximale_Benutzung
