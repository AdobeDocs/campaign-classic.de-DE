---
product: campaign
title: Weitere Besonderheiten der v7-Integration
description: Erfahren Sie, was nur für On-Premise- und Hybrid-Bereitstellungen von Campaign v7 für die Integrationen gilt, die auch in Campaign v8 verfügbar sind
feature: Integrations
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: 187621a5-98a5-4137-b448-3a17c1934003
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 130c4ff598cebc007b35158b6f85310c3fc54609
workflow-type: tm+mt
source-wordcount: '1011'
ht-degree: 39%
---
# Weitere Besonderheiten der v7-Integration {#other-v7-specificities}

Die folgenden Integrationen sind in Campaign v7 und v8 gleich. Sie sind in der Dokumentation zu [Campaign v8“ &#x200B;](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/connect/integration){target="_blank"}. Auf dieser Seite wird beschrieben, was nur für On-Premise- und Hybridbereitstellungen gilt.

## Experience Cloud-Trigger {#triggers}

Weitere Informationen zur Verwendung dieser Funktion finden Sie in der [&#x200B; zu Campaign v8 &#x200B;](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/connect/ac-triggers){target="_blank"}.

Im Folgenden finden Sie die Besonderheiten für On-Premise- und Hybridbereitstellungen:

* Um Experience Cloud-Trigger zu implementieren, aktualisieren Sie den Authentifizierungstyp in der Konfigurationsdatei „config-&lt;**-name>.xml“ in das Entwicklerkonsolen-Projekt** führen Sie dann einen `config -reload` aus und starten Sie den Pipeline-Prozess neu:

  ```
  <pipelined ... authType="imsJwtToken"  ... />
  ```

* Nachdem Sie die Pipeline-Option konfiguriert haben, starten Sie den Pipeline-Prozess neu, damit die Änderungen wirksam werden:

  ```
  nlserver restart pipelined@instance
  ```

* Wenn der Pipeline-Prozess mit dem Fehler „Keine Aufgabe entspricht der Maske pipelined@instance&quot; fehlschlägt, unterstützt Ihre Adobe Campaign-Version die Pipeline nicht. Überprüfen Sie, ob das Pipeline-Element in der Konfigurationsdatei vorhanden ist. Wenn nicht, aktualisieren Sie auf Campaign 20.3 / Gold Standard 11 oder höher.
* Wenn der Pipeline-Prozess mit dem Fehler „Der Betreff muss eine gültige Organisation oder ein gültiger Client sein“ fehlschlägt, überprüfen Sie, ob die Organisations-ID (ImsOrgId) in der Datei **serverConf.xml** festgelegt ist. Überprüfen Sie außerdem, ob eine leere Organisations-ID in der Konfigurationsdatei der Instanz die standardmäßige überschreibt. Wenn vorhanden, entfernen Sie sie.

## Adobe Experience Manager {#aem}

Weitere Informationen zur Verwendung dieser Funktion finden Sie in der [&#x200B; zu Campaign v8 &#x200B;](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/connect/ac-aem){target="_blank"}.

Im Folgenden finden Sie die Besonderheiten für On-Premise- und Hybridbereitstellungen:

Es wird dringend empfohlen, eine speziell AEM zugewiesene Sicherheitszone zu erstellen. Weitere Informationen hierzu finden Sie im [Installationshandbuch](../../installation/using/security-zones.md). Damit Adobe Experience Manager eine Verbindung zu Adobe Campaign über eine Anmeldung und ein Kennwort herstellen kann, öffnen Sie die Konfigurationsdatei **serverConf.xml**, greifen Sie auf das Attribut **allowUserPassword** der ausgewählten Sicherheitszone zu und legen Sie es auf **true** fest.

## Assets {#assets}

Weitere Informationen zur Verwendung dieser Funktion finden Sie in der [&#x200B; zu Campaign v8 &#x200B;](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}.

Im Folgenden finden Sie die Besonderheiten für On-Premise- und Hybridbereitstellungen:

Im Kontext einer Adobe Campaign On-Premise-Umgebung ist die Integration mit Assets nur verfügbar, wenn AEM Assets ebenfalls On-Premise ist.

Freigegebene Assets der Adobe Experience Cloud können in E-Mails und Landingpages wie nachfolgend beschrieben eingesetzt werden:

1. Erstellen Sie eine neue E-Mail oder eine neue Landingpage.

   Wenn Sie Assets aus der Adobe Experience Manager Assets-Bibliothek verwenden, verwenden Sie eine Versandvorlage, die beim Konfigurieren [&#x200B; Integration erstellt wurde &#x200B;](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets#integrating-with-aem-assets){target="_blank"}Dokumentation zu Campaign v8).

   Sollten Sie über keine spezielle Vorlage verfügen, vergewissern Sie sich, dass in den **Eigenschaften** des Versands im Feld **[!UICONTROL Inhaltserstellung]** (im **[!UICONTROL Erweitert]**-Tab) die Option **DCE** ausgewählt ist und dass das externe AEM-Konto, das Sie für den Zugriff auf Ihre AEM-Assets-Bibliothek verwenden möchten, angegeben ist.

1. Wählen Sie im Bearbeitungsfenster die Option zum Einfügen eines Bilds aus:

   * Wenn Sie sich im [Standard-Bearbeitungsmodus](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-the-email-content.html?lang=de#adding-images){target="_blank"} befinden, wählen Sie aus der **[!UICONTROL Bild]**-Dropdown-Liste die Option **[!UICONTROL Freigegebenes Asset auswählen]** aus.

     ![](assets/dam_insert_image_standard.png)

   * Wenn Sie den [erweiterten Bearbeitungsmodus) &#x200B;](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/content/editing-html-content/about-campaign-html-editor){target="_blank"}Campaign v8-Dokumentation) (DCE) verwenden, gehen Sie zu einem Bildblock und wählen Sie dann über das Kontextmenü die Option **[!UICONTROL Freigegebenes Asset auswählen]** aus.

     ![](assets/dam_insert_image_dce.png)

     >[!NOTE]
     >
     >Das Einfügen von freigegebenen Bildern steht im DCE bei Verwendung des [Web-Zugriffs](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/new/campaign-ui#ui-access){target="_blank"} von Adobe Campaign (Dokumentation zu Campaign v8) nicht zur Verfügung.

1. Wählen Sie im sich öffnenden Fenster das gewünschte Bild aus und bestätigen Sie Ihre Auswahl.

   Die verfügbaren Bilder stammen je nach der Konfiguration Ihrer Adobe Campaign-Instanz entweder aus Ihrer Adobe Experience Cloud-Bibliothek oder aus Ihrer AEM Assets-Bibliothek. Weitere Informationen finden Sie [&#x200B; Abschnitt „Zugriff auf Assets konfigurieren](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"} (Dokumentation zu Campaign v8).

   ![](assets/dam_shared_image_selection.png)

>[!NOTE]
>
>Wenn Sie die Integration mit Adobe Target nutzen, haben Sie die Möglichkeit, ein freigegebenes Bild als Standardbild zu verwenden. Weitere Informationen finden Sie [dieser Seite](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/connect/ac-at){target="_blank"} (Dokumentation zu Campaign v8).

## Adobe Target {#target}

Weitere Informationen zur Verwendung dieser Funktion finden Sie in der [&#x200B; zu Campaign v8 &#x200B;](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}.

Im Folgenden finden Sie die Besonderheiten für On-Premise- und Hybridbereitstellungen:

Wenden Sie sich als gehosteter oder Hybrid-Kunde an Ihren Adobe-Support-Mitarbeiter, um die Integration mit Adobe Target zu konfigurieren. Die folgenden Schritte gelten nur für On-Premise-Kunden.

Diese Integration erfordert:

* Organisationen in [!DNL Adobe CX Enterprise] und Adobe Target
* Adobe-Target-Rawbox für Adobe Campaign.

Gehen Sie wie folgt vor, um diese Integration in Adobe Campaign zu konfigurieren:

1. Installieren Sie das integrierte Paket **[!UICONTROL Integration mit Adobe Experience Cloud]**. [Weitere Informationen](../../platform/using/working-with-data-packages.md#installing-a-standard-package)

   Mit diesem Paket erhalten Sie über Digital Asset Manager Zugriff auf die freigegebenen Assets.

1. Aktivieren Sie die Verbindung über IMS (Adobe ID-Verbindungs-Service), wenn Sie in Ihren E-Mails freigegebene Bilder von Adobe Experience Cloud verwenden möchten. [Weitere Informationen](../../integrations/using/about-adobe-id.md)
1. Navigieren Sie zu **[!UICONTROL Administration > Plattform > Optionen]** und konfigurieren Sie die Server- und Organisations (Mandanten)-Optionen für Adobe Target:

   ![](assets/tar_options.png)

   * **[!UICONTROL TNT_EdgeServer]**: Der für die Integration verwendete Adobe Target-Server. Diese Option ist standardmäßig ausgefüllt. Dieser Wert entspricht der Adobe-Target-**[!UICONTROL Server-Domain]** und wird vom Wert **/m2** gefolgt. Beispiel: **tt.omtrdc.net/m2**.
   * **[!UICONTROL TNT_MandantName]**: Adobe Target-Organisationsname. Dieser Wert entspricht dem Adobe-Target-**[!UICONTROL Client-Namen]**.

>[!CAUTION]
>
>Bei hybriden und gehosteten Architekturen müssen diese Optionen auf allen Servern eingestellt werden, einschließlich [Mid-Sourcing-Server](../../installation/using/mid-sourcing-server.md) und [Ausführungsinstanz](../../message-center/using/configuring-instances.md#execution-instance).

## Zielgruppenfreigabe {#audience-sharing}

Weitere Informationen zur Verwendung dieser Funktion finden Sie in der [&#x200B; zu Campaign v8 &#x200B;](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences){target="_blank"}.

Im Folgenden finden Sie die Besonderheiten für On-Premise- und Hybridbereitstellungen:

Bevor Sie eine Anfrage an Adobe für die Integration der Zielgruppenfreigabe senden, stellen Sie sicher, dass Adobe Identity Management System (IMS) auf Ihrem System aktiviert ist. [Weitere Informationen](../../integrations/using/about-adobe-id.md).
