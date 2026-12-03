---
product: campaign
title: Erste Schritte mit Berichten
description: Erfahren Sie mehr über Berichte in Campaign Classic v7 und finden Sie die Seiten, die für Campaign v7 und v8 üblich sind
feature: Reporting, Monitoring
exl-id: 5c0f1a52-3d4e-4b7a-9a59-6f1b2c8d7e41
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: 64e07f44352a5e0f6463e61cd3352c2193e553f3
workflow-type: tm+mt
source-wordcount: '616'
ht-degree: 24%
---
# Erste Schritte mit Berichten {#reporting-overview}

>[!NOTE]
>
>Im Zuge der Umstellung von Campaign v7 auf v8 wurde die Campaign Classic-Dokumentation optimiert und neu organisiert. Allgemeine Funktionen sind jetzt nur noch in der Dokumentation zu Campaign v8 verfügbar. Weitere Informationen zum Reporting finden Sie in der [Dokumentation zu Campaign v8](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target=_blank}.
>
>[![Bild](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}

Mit Adobe Campaign können Sie Statistiken zu den Datenbankdaten mit integrierten Berichten, deskriptiver Analyse, benutzerdefinierten Berichten und Cubes erstellen. Die meisten dieser Funktionen sind in Campaign v7 und v8 identisch: Sie werden in der Dokumentation zu Campaign v8 dokumentiert. Auf dieser Seite werden sie aufgelistet. Außerdem werden die Besonderheiten von Campaign Classic v7 erläutert.

## Berichte in Campaign v7 und v8 {#v8-documentation}

* [Erste Schritte mit Berichten](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}: die Reporting-Tools und die integrierten Berichte.
* [Integrierte Berichte](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports){target="_blank"}: Wie Sie darauf zugreifen können und [Globale Berichte](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports){target="_blank"} und [Versandberichte](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/analytics/reports/ac-reports/delivery-reports){target="_blank"}.
* [Best Practices für das Reporting](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/best-practices){target="_blank"}: Analysieren Sie Ihre Anforderungen und optimieren Sie das Design Ihrer Berichte.
* [Populationen analysieren](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/analyzing-populations/about-descriptive-analysis){target="_blank"}: Erstellen Sie mit dem Assistenten beschreibende Analyseberichte, verwalten Sie diese und verwenden Sie Anwendungsfälle.
* [Neue Berichte erstellen](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/analytics/reports/custom-reports){target="_blank"}: Die wichtigsten Schritte zum Erstellen eines benutzerdefinierten Berichts und zum [Erstellen eines neuen Berichts](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/creating-new-reports/creating-a-new-report){target="_blank"}, zum Erfassen von Daten, Tabellen, Diagrammen, Layouts, bedingten Inhalten, erweiterten Funktionen, Eigenschaften, Zugriff und Aktionen.
* [Erste Schritte mit Cubes](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes){target="_blank"}: Erstellen Sie Cubes und Indikatoren und verwenden Sie Pivot-Tabellen, um Daten zu untersuchen.

## Spezifische Berichte in Campaign v7 {#v7-specificities}

### Volumes {#volumes}

* Bei Verwendung des Marketing Analytics-Moduls dürfen die Berichtsdaten 10 Millionen Zeilen nicht überschreiten.
* Auf Cubes basierende Berichte können als Standard für Datenvolumina unter 5 Millionen Faktenzeilen verwendet werden.

>[!CAUTION]
>
>**Marketing-Analyse** ist ein Adobe Campaign-Modul. Damit Sie Cubes und Pivot-Tabellen verwenden können, muss sie auf Ihrer Instanz installiert sein.

### E-Mail-Versandraten {#delivery-rates}

In Campaign v7 entwickelt sich die Erfolgsrate **1&rbrace; eines E-Mail-Versands wie folgt:**

* Wenn die Nachricht an den MTA weitergeleitet wird, beginnt die Rate bei 100 % und das Protokoll wird **gesendet**.
* Wenn ein Hardbounce gemeldet wird, sinkt die Rate und das Protokoll ist **Fehlgeschlagen**.
* Wenn ein temporärer Bounce gemeldet wird, ändert sich die Rate nicht sofort und das Protokoll wird **gesendet**.
* Wenn der erneute Versuch eines temporären Bounces erfolgreich ist, ändert sich die Rate nicht und das Protokoll wird **gesendet**.
* Wenn der erneute Versuch fehlschlägt, sinkt die Rate und das Protokoll ist **Fehlgeschlagen**.

In Campaign v8 unterscheidet sich die Berechnung beim Umgang mit E-Mail-Feedback durch den E-Mail-Feedback-Service (EFS). Weitere Informationen finden Sie unter [Datenfrische und E-Mail-Versandraten](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports#data-freshness){target="_blank"}.

### Aktualität der Daten {#data-freshness}

In Campaign v7 wird der Versand auf der Marketing-Instanz ausgeführt, was eine schnellere Rückgabe des MTA-Feedbacks ermöglicht. In Campaign v8 werden die Versandlogs stündlich von der Mid-Sourcing-Instanz in die Marketing-Instanz kopiert und die Zähler werden alle 10 Minuten aktualisiert.
