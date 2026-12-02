---
product: campaign
title: Importieren und Exportieren von Daten
description: Suchen Sie die Campaign v8-Seiten, auf denen Importe und Exporte beschrieben werden, und die Informationen, die für On-Premise- und Hybridbereitstellungen spezifisch sind
feature: Monitoring
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 2cbf3f2b-515c-4aef-80c7-b26a76d7f434
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 12%
---

# Importieren und Exportieren von Daten {#import-and-export-data}

Mit Campaign können Sie Daten aus Dateien in die Datenbank laden und aus ihr extrahieren. Sie können einmalige Aufträge mit den Import- und Exportassistenten ausführen oder sie in Workflows automatisieren.

>[!NOTE]
>
>Im Zuge der Umstellung von Campaign v7 auf v8 wurde die Campaign Classic-Dokumentation optimiert und neu organisiert. Allgemeine Funktionen sind jetzt nur noch in der Dokumentation zu Campaign v8 verfügbar. Auf dieser Seite werden diese Seiten aufgelistet und die Informationen beschrieben, die für On-Premise- und Hybridbereitstellungen spezifisch sind.
>
>[![Bild](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}

## Importieren und Exportieren in der Dokumentation zu Campaign v8 {#v8-documentation}

* [Daten importieren und exportieren](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"} (Campaign v8-Dokumentation): Übersicht über alle Import- und Exportseiten.
* [Verwenden der Import- und Exportassistenten](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (Dokumentation zu Campaign v8): Schritt für Schritt einen Import oder Export konfigurieren, Felder zuordnen, Daten abstimmen und Fehler beheben.
* [Importbeispiele](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-operations-samples){target="_blank"} (Dokumentation zu Campaign v8): Allgemeine Beispiele zum Importieren einer Empfängerliste, Hinzufügen neuer Datensätze, Aktualisieren, Einfügen und Anreichern von Daten.
* [Ausführung von Aufträgen überwachen](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/monitoring-jobs-execution){target="_blank"} (Dokumentation zu Campaign v8): Import- und Exportaufträge verfolgen, ihre Protokolle und Zurückweisungen lesen und ihre Status verstehen.
* [Dateien komprimieren und verschlüsseln](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} (Campaign v8-Dokumentation): Komprimieren und verschlüsseln Sie die exportierten Dateien und entpacken und entschlüsseln Sie die importierten Dateien.
* [Best Practices für SFTP](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (Dokumentation zu Campaign v8): Sichere Verwendung des SFTP-Servers und Fehlerbehebung bei Verbindungsproblemen.
* [Best Practices für Import und Export](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-export-best-practices){target="_blank"} (Dokumentation zu Campaign v8): Halten Sie Ihre Daten konsistent und vermeiden Sie häufige Fehler.

## Spezifisch für On-Premise- und Hybridbereitstellungen {#on-premise-hybrid}

### Installieren der Komprimierungs- und Verschlüsselungs-Dienstprogramme {#install-utilities}

Wenn Sie Adobe Campaign On-Premise installieren, installieren Sie das gewünschte Dienstprogramm (z. B. GPG oder GZIP) sowie die erforderlichen Schlüssel (Verschlüsselungsschlüssel) auf dem Anwendungsserver. Führen Sie dann die unter &quot;[&#x200B; und Verschlüsseln von Dateien“ &#x200B;](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} Schritte aus (Dokumentation zu Campaign v8).

### Konfigurieren der Vorab-Bearbeitungsbefehle {#preprocessing-commands}

Wenn Sie mit einer Hybrid-Bereitstellung arbeiten, können Sie die Vorverarbeitungsbefehle zum Entpacken oder Entschlüsseln von Dateien direkt aus der Server-Konfigurationsdatei (serverConf.xml) konfigurieren. [Erfahren Sie, wie Sie Vorverarbeitungsbefehle in der Server-Konfigurationsdatei konfigurieren](../../installation/using/the-server-configuration-file.md#preprocesscommand).

### Control Panel-Anforderungen {#control-panel}

Um GPG-Schlüssel zu verwalten oder Ihren SFTP-Server-Speicher mit dem Control Panel zu überwachen, muss Ihre Instanz mit dem [neuesten GA-Build](../../rn/using/rn-overview.md) aktualisiert werden. Erfahren Sie in [diesem Abschnitt](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version), wie Sie Ihre Version überprüfen.

Um Dateien mit einem im Control Panel generierten Schlüssel zu entschlüsseln, muss Ihre Instanz ebenfalls auf AWS gehostet werden. Um zu überprüfen, ob Ihre Instanz auf AWS gehostet wird, folgen Sie den Schritten auf [dieser Seite](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=de){target="_blank"}.

### Fehlerbehebung für den Fehler „Host-Name konnte nicht aufgelöst werden“ {#resolve-host-name}

Wenn eine Dateiübertragung mit dem Fehler „Host-Name konnte nicht aufgelöst werden“ fehlschlägt, werden die Sitzungsprotokolle und die Dateiprüfungen in den Best Practices für [SFTP-Server](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (Dokumentation zu Campaign v8) beschrieben. Wenn Sie auf den Adobe Campaign-Server zugreifen können, überprüfen Sie außerdem Folgendes:

1. Überprüfen Sie, ob der Server-Name dem lokalen DNS-Server hinzugefügt wurde.
1. Wenn ja, führen Sie den folgenden Befehl auf dem Adobe Campaign-Server aus, um die IP-Adresse abzurufen:

   `nslookup <server domain name>`

   Dadurch wird bestätigt, dass der FTP-Server funktioniert und vom Adobe Campaign-Anwendungsserver aus erreichbar ist.

1. Führen Sie die Befehle tracert und telnet vom Adobe Campaign-Server zum SFTP-Server aus, um festzustellen, ob Verbindungsprobleme vorliegen.
