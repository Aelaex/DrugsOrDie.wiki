Welcome to the DrugsOrDie wiki!
## Daten der Patien.
*  **PatientenID** 
***

*  PLZ :int
*  _Wohnort_ :string
*  Straße :string
*  Hausnummer :string
*  Name :string
*  Vorname :string
*  Gerburstag :Date
*  Geschlecht :string
*  Telefon :string
*  nächster Besuch : Datetime
*  Letzterbekanterstatus : string
*  _Vorerkrankungen : List<> Vorerkrankungen_
*  _Allergien : List<> Allergien_
*  _Kostengesamt_ : double
*  _Patienbesuche_gesamt_ :int
*  _Liste_Patientenbesuche_ : List<> Patientenbesuche

## Patienbesuch Forms 
* **PatientenbesuchsID**
* PatientenID
***
* Einlieferungszeitpunkt:DateTime
* Einliferungs-Staus-> cABCDE Problem :String
* GrundDesBesuches :string
* Dauer de Besuches :TimeSpan
* _Symtome Liste_ :List<> Symptome
* _get_BehandlungsListe_ :List<> Behandlung (als Option nur vor ort/nur ambulant/alle)
* _Matrialverbauch Liste_ :List<> Medikamente
* _Kosten_ :double

## Behandlungsliste:
* **BehandlungsID**
* PatientenbesuchsID
* MedikamentenID
***
* ambulant/vorort :string
* behandlung :string
* Benutzung pro Tag :double
* Dauer in Tage :int 
* AnzahlErhalteneMedikamente :int

## Medikamentenliste:
* **MedikamentenID**
***
* Bezeichnung :string
* Kosten pro Verschreibung :double
* Anzahl_maximale_Benutzung :int

## Symptomliste:
* ** SymptomID**
* PatientenbesuchsID
***
bezeichnung :string

## Allergienliste:
* ** AllergienID**
* PatinetenID
***
bezeichnung :string

## Vorerkrankunsliste:
* **VorerkrankungID**
* PatientenID
***
bezeichnung :string