---
product: campaign
title: Über SMS-Nachrichten
description: Erfahren Sie mehr über SMS-Nachrichten in Campaign Classic v7 und finden Sie die gemeinsamen Seiten für Campaign v7 und v8
feature: SMS
role: User
exl-id: 17c41870-f88a-45a8-8384-fe7c1caab5fa
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '505'
ht-degree: 18%
---
# Über SMS-Nachrichten{#about-sms-channel}

Erstellen Sie mit Adobe Campaign SMS-Sendungen, um personalisierte Textnachrichten an Ihre Audience zu senden.

>[!NOTE]
>
>Im Zuge der Umstellung von Campaign v7 auf v8 wurde die Campaign Classic-Dokumentation optimiert und neu organisiert. Allgemeine Funktionen sind jetzt nur noch in der Dokumentation zu Campaign v8 verfügbar.

>[!BEGINTABS]

>[!TAB Dokumentation zum SMS-Kanal]

Weitere Informationen zum SMS-Kanal finden Sie in der [Dokumentation zu Campaign v8](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/sms){target=_blank}.


[![Bild](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/sms){target="_blank"}


>[!TAB Erstellung eines SMS-Versands]

Die wichtigsten Schritte zum Erstellen und Senden eines SMS-Versands **finden Sie in der Dokumentation zu Campaign v8**:

* [SMS-Versand erstellen](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/create-sms){target="_blank"}: Erfahren Sie, wie Sie einen SMS-Versand erstellen.
* [Inhalt definieren](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/sms-content){target="_blank"}: Erfahren Sie, wie Sie den Inhalt eines SMS-Versands definieren und personalisieren können.
* [Zielgruppe für Select](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/sms-audience){target="_blank"}: Erfahren Sie, wie Sie die Zielgruppe eines SMS-Versands einrichten.
* [SMS-Testsendungen durchführen](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/sms-proofs){target="_blank"}: Erfahren Sie, wie Sie einen SMS-Versand testen können.
* [An Zielgruppe senden](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/sms-send){target="_blank"}: Erfahren Sie, wie Sie einen SMS-Versand an eine Zielgruppe senden.


>[!TAB SMS-Kanalkonfiguration]

Auf diesen Seiten erfahren Sie in der Dokumentation zu Campaign v8 **, wie Sie den SMS-Kanal** konfigurieren:

* [SMS-Versandeinstellungen](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/config-sms/sms-delivery-settings){target="_blank"}: Erfahren Sie, wie Sie einen SMS-Versand einrichten.
* [Einstellungen für externes SMPP-Konto](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/config-sms/smpp-external-account){target="_blank"}: Erfahren Sie, wie Sie das externe SMPP-Konto konfigurieren.
* [Validieren einer SMPP-Verbindung](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connection){target="_blank"}: Erfahren Sie, wie Sie eine SMPP-Verbindung validieren.
* [Mid-Sourcing-Infrastruktur](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/config-sms/sms-mid-sourcing){target="_blank"}: Erfahren Sie, wie Sie einen SMS-Versand in einer Mid-Sourcing-Infrastruktur konfigurieren.
* [Beschreibung des SMPP-Connectors](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connector-delivery){target="_blank"}: Erfahren Sie mehr über die Einstellungen des SMPP-Connectors in Sendungen.


>[!ENDTABS]

## Campaign Classic-spezifische Konfiguration {#v7-specificities}

Auf den folgenden Seiten werden die Konfiguration und der Vorgang des SMS-Kanals beschrieben, die spezifisch für Campaign Classic v7 sind:

* [SMS auf einer eigenständigen Instanz konfigurieren](sms-set-up.md): Erstellen Sie das externe SMPP-Konto, legen Sie die Transliteration der Zeichen, die Textcodierungen und die automatische Antwort fest.
* [Konfigurieren von SMS in einer Mid-Sourcing-Infrastruktur](sms-set-up-mid.md): Erstellen Sie den SMS-Operator und die externen Konten auf den Mid-Sourcing- und Marketing-Servern.
* [SMS-Connector-Protokoll und Einstellungen](sms-protocol.md): das SMPP-Protokoll, die PDUs und die Connector-Einstellungen.
* [Zusätzliche Konfiguration](sms-send.md): Erweiterte Versandparameter, eingehende Nachrichten, das InSMS-Schema und automatische Antworten.
* [SMS-Fehlerbehebung](troubleshooting-sms.md): Diagnostizieren Sie die häufigsten Probleme mit externen Konten, Anbietern und dem Nachrichtenversand.
