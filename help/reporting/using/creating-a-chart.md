---
product: campaign
title: Erstellen eines Diagramms
description: Erfahren Sie, wie Sie ein Diagramm erstellen
feature: Reporting, Monitoring
badge-v8: label="Also applies to v8" type="Positive" tooltip="Also applies to Campaign v8"
exl-id: d32b614f-82c1-4363-816c-4ebedaa5cfe9
TQID: 'https://experienceleague.adobe.com/-212hQNHR-f8ktM3kNKiHgYw4C8Ql71dbZtOX7zoKqc'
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
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 00c9aab788ae3d4fb600d08b9ab9604e3a14d7af
workflow-type: ht
source-wordcount: '578'
ht-degree: 100%
---
# Erstellen eines Diagramms{#creating-a-chart}



Die Daten in der Datenbank können auch erfasst und in einem Diagramm angezeigt werden. Adobe Campaign bietet verschiedene Möglichkeiten zur grafischen Darstellung. Ihre Konfiguration wird nachfolgend beschrieben.

Grafiken werden wie Tabellen direkt in eine Berichtseite eingefügt, über das Kontextmenü oder die Symbolleiste.

## Erstellungsetappen {#creation-steps}

Gehen Sie wie folgt vor, um eine Grafik in einem Bericht zu erstellen:

1. Öffnen Sie die Seite, in der die Grafik angezeigt werden soll, und wählen Sie den Grafiktyp in der Symbolleiste aus.

   ![](assets/s_advuser_report_page_activity_04.png)

1. Geben Sie einen Namen und eine Beschriftung ein. Bei Bedarf können Sie die Position der Beschriftung über die Dropdown-Liste verändern.

   ![](assets/s_ncs_advuser_report_wizard_018.png)

1. Klicken Sie auf den Tab **[!UICONTROL Daten]**, um die Datenquelle sowie die zu berechnenden Serien zu bestimmen.

   Die in der Grafik anzuzeigenden Statistiken können über eine Abfrage oder über Kontextdaten, d. h. die von der eingehenden Transition der betreffenden Seite übertragenen Daten, berechnet werden. Lesen Sie hierzu den Abschnitt [Kontextdaten verwenden](../../reporting/using/using-the-context.md#using-context-data).

   * Klicken Sie auf den Link **[!UICONTROL Daten filtern...]**, um die Kriterien zur Filterung der Daten zu bestimmen.

     ![](assets/reporting_graph_add_filter.png)

   * Um kontextuelle Daten zu verwenden, wählen Sie **[!UICONTROL Kontextuelle Daten]** aus der Dropdown-Liste **[!UICONTROL Quelle]** aus und klicken Sie auf den Link **[!UICONTROL Erweiterte Einstellungen...]**. Wählen Sie dann die Daten aus, auf die sich die Statistiken beziehen sollen.

     ![](assets/reporting_graph_from_context.png)

     Sie haben nun auf die kontextuellen Daten Zugriff, um die in der Grafik anzuzeigenden Werte zu bestimmen:

     ![](assets/reporting_graph_select-from_context.png)

## Grafiktypen und ihre Parameter {#chart-types-and-variants}

Adobe Campaign bietet drei verschiedene Möglichkeiten zur grafischen Darstellung. Diese werden nachfolgend beschrieben.

Der Grafiktyp wird beim Einfügen in die Seite ausgewählt.

![](assets/s_advuser_report_page_activity_04.png)

Er kann im Abschnitt **[!UICONTROL Grafiktyp]** des Tabs **[!UICONTROL Allgemein]** der Grafik geändert werden.

![](assets/reporting_change_graph_type.png)

Die Varianten hängen vom gewählten Diagrammtyp ab. Diese werden über den Link **[!UICONTROL Varianten…]** ausgewählt.

### Aufschlüsselung: Kreisdiagramm {#breakdown--pie-charts}

Diese Darstellungsform bietet eine Übersicht der jeweiligen Anteile der gemessenen Elemente.

Die Anzeige in Form von Sektoren beschränkt die Analyse auf eine Variable.

![](assets/reporting_graph_type_sector_1.png)

Über den Link **[!UICONTROL Grafikparameter...]** kann das Rendering der Grafik angepasst werden.

![](assets/reporting_graph_type_sector_2.png)

Für eine Darstellung in Form von Sektoren muss zunächst der Wert des inneren Radius im entsprechenden Feld eingegeben werden.

Beispiel:

Ein Wert von 0,00 zeichnet einen ganzen Kreis.

![](assets/s_ncs_advuser_report_sector_exple1.png)

Ein Wert von 0,40 zeichnet einen Kreis mit einem Radius von 40 %.

![](assets/s_ncs_advuser_report_sector_exple2.png)

Ein Wert von 1,00 zeichnet nur den äußeren Ring des Kreises.

![](assets/s_ncs_advuser_report_sector_exple3.png)

### Entwicklung: Kurven und Flächen {#evolution--curves-and-areas}

Diese grafische Darstellungsform zeigt die Entwicklung einer oder mehrerer Messungen über einen Zeitraum hinweg.

![](assets/reporting_graph_type_curve.png)

### Vergleich: Histogramme {#comparison--histograms}

Histogramme ermöglichen den Vergleich unterschiedlicher Werte von einer oder zwei Variablen.

Für diese Art von Grafik stehen folgende Optionen im Fenster **[!UICONTROL Grafikparameter]** zur Verfügung:

![](assets/reporting_select_graph_var.png)

Aktivieren Sie die Option **[!UICONTROL Legende anzeigen]**, damit die Legende mit der Grafik angezeigt wird. Daraufhin kann ihre Position bestimmt werden:

![](assets/reporting_select_graph_legend.png)

Wenn sich die Werte dazu eignen, können Sie sie stapeln.

![](assets/reporting_graph_type_histo.png)

Bei Bedarf können Sie die Anzeigereihenfolge der Werte umkehren. Aktivieren Sie hierzu die Option **[!UICONTROL Umgekehrte Stapelung]**.

### Konversion: Trichter {#conversion--funnel}

Diese Art von Grafik zeigt die Konversionsrate der gemessenen Elemente.

## Interaktion mit der Grafik {#interaction-with-the-chart}

Sie können eine Aktion definieren, wenn der Benutzer auf das Diagramm klickt. Öffnen Sie das Fenster **[!UICONTROL Interaktionsereignisse]** und wählen Sie die Aktion aus, die Sie ausführen möchten.

Mögliche Interaktionstypen und ihre Konfigurationen werden in [diesem Abschnitt](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/content/web-forms/static-elements-in-a-web-form#inserting-html-content){target="_blank"} (Dokumentation zu Campaign v8) ausführlich beschrieben.

![](assets/s_ncs_advuser_report_wizard_017.png)

## Berechnen von Statistiken {#calculating-statistics}

Sie können in den Grafiken Statistiken über die abgerufenen Daten anzeigen.

Diese Statistiken werden im Bereich **[!UICONTROL Serienparameter]** des Tabs **[!UICONTROL Daten]** definiert.

Um eine neue Statistik zu erstellen, klicken Sie auf das Symbol **[!UICONTROL Hinzufügen]** und nehmen Sie im entsprechenden Fenster Konfigurationen vor. Die verfügbaren Berechnungstypen werden nachfolgend beschrieben.

![](assets/reporting_add_statistics.png)

Weiterführende Informationen hierzu finden Sie in [diesem Abschnitt](../../reporting/using/using-the-descriptive-analysis-wizard.md#statistics-calculation).
