# Datenimport aus dem Klinik EDV-System

## &Uuml;bersicht
In OP-LOG Chirurgie werden bereits mehrere Formate unterstützt, mit denen durchgeführte Prozeduren importiert werden können. Hierbei werden die Prozeduren mit ihren OPS-Kodes (Operationen und Prozeduren Schlüssel) wie sie im "OPS 2008 Systematischen Verzeichnis" vorkommen, eingelesen. Die Operationen müssen hierzu in einer normalen Textdatei mit durch Semikolon getrennten Werten vorliegen. Das genaue Format dieser Datei entnehmen Sie bitte dieser Seite, der Software, der Hilfedatei oder der Plugin-Dokumentation.

## Operationen importieren

1. Beim Datenimport wird zunächst aus Ihrem EDV-System eine Textdatei in einem bestimmten Format erzeugt. In jeder Zeile stehen durch Semikolon ';' getrennte Werte wie Datum, OPS-Kode, Chirurgen-Name usw.
2. Aus OP-LOG Chirurgie wird diese Textdatei dann eingelesen. Nähere Einzelheiten finden Sie in der Online-Hilfe.
Dieser Datenimport kann halbautomatisch oder vollautomatisch erfolgen.

Falls in Ihrer Klinik aus irgendeinem Grund ein anderes Format gewünscht wird oder einfacher zu handhaben wäre, können wir dieses gerne für Sie anpassen. Hierzu müssen Sie uns lediglich eine Beispieldatei mit einigen Beispiel-Datenzeilen schicken.

## Datenquellen
Zusätzlich zu dem bereits vorhandenem Format können Sie Operationen aus einer beliebigen Datenquelle importieren. Hierzu müssen Sie mit dem Microsoft .NET Framework 2.0 eine DLL erstellen, die bestimmte Schnittstellen implementiert, welche von der Software OP-LOG Chirurgie definiert ist. Sobald sie diese Datei in das Verzeichnis "Plugins" kopieren, können Operationen nun auf die von Ihnen programmierte Art und Weise importiert werden. Hierdurch könnten Sie z.B. direkt auf die Datenbank des EDV-Systems Ihres Krankenhauses zugreifen, welches die Operationsdaten enthält. Sie können damit Operationen importieren:

* aus Textdateien
* aus Datenbanken
* aus dem Internet indem Sie auf einen Webservice zugreifen
* ...

## Plugin-Schnittstelle
Hier finden Sie die Dokumentation zur Erstellung eines Plugins - also einer Schnittstelle - mit der Sie ausgeführte Prozeduren aus einer beliebigen Datenquelle importieren können. Ebenfalls enthalten ist der vollständige Source Code der Plugins sowie der benötigten Basisklassen.

Wenn Sie Hilfe bei der Erstellung eines solchen Plugins benötigen, können Sie sich selbstverständlich gerne an uns wenden. Benutzen Sie hierzu das Kontaktformular auf dieser Website.

* Plugin Dokumentation Hilfedatei (.chm) | [download](https://github.com/ChristophEMaurer/OPLOG/raw/master/operationen/www/download/sdk/Plugins.zip)

* SDK und Source Code (.zip) | [download](https://github.com/ChristophEMaurer/OPLOG/raw/master/operationen/www/download/sdk/OperationenImport.zip)

## Import-Formate

Es gibt bereits mehrere Formate. Klicken Sie im Programm OP-LOG Chirurgie auf "Extras > Datenimport > ausgeführte Prozeduren importieren", um ein bestimmtes Format auszuwählen. Hier eine Übersicht:

**Format: 1 ICPM-Kode und 1 Operateur pro Zeile | (Operationen.OperationenImportOrbis.dll) | [download](https://github.com/ChristophEMaurer/OPLOG/raw/master/operationen/www/download/import/OperationenImportOrbis.txt)**

**Format: 5 ICPM-Kodes und 3 Operateure pro Zeile | (Operationen.OperationenImportCSV.dll) | [download](https://github.com/ChristophEMaurer/OPLOG/raw/master/operationen/www/download/import/OperationenImportCSV.txt)**
 
**Format: 3 ICPM-Kodes und 3 Operateure pro Zeile | (Operationen.OperationenImportIcpm3Op3CSV.dll) | [download](https://github.com/ChristophEMaurer/OPLOG/raw/master/operationen/www/download/import/OperationenImportIcpm3Op3CSV.txt)**
 
**Format: 5 ICPM-Kodes und 3 Operateure pro Zeile | (Operationen.OperationenImportIcpm5Op3CSV.dll) | [download](https://github.com/ChristophEMaurer/OPLOG/raw/master/operationen/www/download/import/OperationenImportIcpm5Op3CSV.txt)**
 
**Sie benötigen ein neues Format?**

Schicken Sie uns eine Beispieldatei mit wenigen Zeilen und der Datenimport wird für Sie angepasst.
