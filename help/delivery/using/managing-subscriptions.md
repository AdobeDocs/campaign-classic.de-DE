---
product: campaign
title: Verwalten von Abonnements
description: Erfahren Sie mehr über das Verwalten von Abonnements in Adobe Campaign.
badge-v8: label="Also applies to v8" type="Positive" tooltip="Also applies to Campaign v8"
feature: Subscriptions
role: User
exl-id: 16dddd4a-2e1a-4c78-8168-f656657bb9b8
TQID: 'https://experienceleague.adobe.com/BrXFZAa9EiCWFYN6DabgLk9pjw3rS5TXCgzV63e5xmE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e95a583b-fcfa-4524-8666-46a29c828119
    internal-label: Email messaging
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: f4da0e76-df77-451e-ad61-21afb7bd8810
    internal-label: Manage deliverability
  - id: d4adbfcb-4ec0-5691-b003-d940294aa34c
    internal-label: Subscriptions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '1259'
ht-degree: 99%
---
# Verwalten von Abonnements{#managing-subscriptions}

## Über Informations-Services {#about-information-services}

Ein Informationsdienst zeichnet sich durch folgende Merkmale aus:

* erfordert eine Anmeldung oder ein Abonnement (Opt-in);
* bietet die Möglichkeit einer gewollten (Opt-out) oder automatischen Abmeldung (begrenzter Service, z. B. bei einem Testangebot);
* verfügt über Mechanismen zur Bestätigung von An- und/oder Abmeldung (einfache Bestätigung, Double-Opt-in usw.);
* protokolliert die Handlungen der angemeldeten Nutzer.

Diese Dienste bieten standardmäßig spezifische Berichte und Statistiken: Verfolgung der angemeldeten Nutzer, Treuegrad, Abmeldekurven usw.

In E-Mail-Sendungen werden die erforderlichen Abmelde-Links automatisch erzeugt. Der gesamte Opt-in- bzw. Opt-out-Prozess läuft vollautomatisch ab und wird dokumentiert, um im Einklang mit der herrschenden Rechtsprechung zu stehen.

Drei verschiedene Anmelde- bzw. Abmeldemodi stehen zur Auswahl:

1. manuell,
1. durch Import (nur Anmeldung),
1. über ein Webformular.

>[!NOTE]
>
>Ein Beispiel zum Erstellen eines Abonnementformulars mit Double-Opt-in finden Sie in [diesem Abschnitt](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/content/web-forms/use-cases-web-forms#create-a-subscription--form-with-double-opt-in){target="_blank"} (Dokumentation zu Campaign v8).

## Informations-Services erstellen {#creating-an-information-service}

Sie haben die Möglichkeit, Abonnements für Informations-Services zu erstellen und zu verwalten und ihnen Bestätigungsnachrichten oder andere automatische Mitteilungen zuzuordnen.

Der Tab **[!UICONTROL Profile und Zielgruppen]** bietet unter dem Link **[!UICONTROL Dienste und Abonnements]** eine Übersicht über alle existierenden Informationsdienste.

![](assets/s_ncs_user_services_new.png)

Um einen vorhandenen Dienst zu bearbeiten, klicken Sie auf seinen Namen. Um einen Dienst zu erstellen, klicken Sie auf die **[!UICONTROL Erstellen]** oberhalb der Liste.

![](assets/s_ncs_user_services_add.png)

* Geben Sie im Feld **[!UICONTROL Titel]** einen Namen für den neuen Dienst ein und wählen Sie den Versandkanal aus: E-Mail, Mobile, Facebook, X (früher bekannt als Twitter) oder Mobile App.

  >[!NOTE]
  >
  >Facebook- und X-Abonnements werden in [diesem Abschnitt](../../social/using/about-social-marketing.md) ausführlich beschrieben. Mobile App-Abonnements werden im Abschnitt [Über den Mobile-App-Kanal](about-mobile-app-channel.md) beschrieben.

* Wählen Sie für einen Dienst vom Typ E-Mail den **Versandmodus**. Die möglichen Modi sind: **[!UICONTROL Newsletter]** oder **[!UICONTROL Viral]**.
* Sie haben die Möglichkeit, bei An- und Abmeldungen **Bestätigungsnachrichten** zu versenden. Wählen Sie in diesem Fall neben den Feldern **[!UICONTROL Anmeldung]** und **[!UICONTROL Abmeldung]** die jeweils zu verwendenden Versandvorlagen aus. Die Vorlagen müssen mit einem Zielgruppen-Mapping des Typs **[!UICONTROL Abonnements]** und ohne Angabe einer Zielgruppe konfiguriert werden. Siehe Abschnitt [Über den E-Mail-Kanal](about-email-channel.md).
* Standardmäßig sind Abonnements unbegrenzt. Sie können jedoch die Option **[!UICONTROL Unbegrenzt]** abwählen und eine Gültigkeitsdauer für den Dienst festlegen. Die Gültigkeitsdauer kann in Tagen (**[!UICONTROL T]**) oder Monaten (**[!UICONTROL M]**) festgelegt werden.

Nachdem der Dienst gespeichert wurde, wird er der Liste „Dienste und Abonnements“ hinzugefügt: Klicken Sie auf seinen Namen, um ihn zu bearbeiten. Mehrere Registerkarten sind verfügbar. Die Registerkarte **[!UICONTROL Abonnements]** wird die Liste aller angemeldeten Benutzer (Unterregisterkarte **[!UICONTROL Aktive Abonnements]**) bzw. aller An- und Abmeldungen (Unterregisterkarte **[!UICONTROL Verlauf]**) angezeigt. Sie haben an dieser Stelle auch die Möglichkeit, Abonnenten hinzuzufügen oder zu entfernen. Siehe [Abonnenten hinzufügen und löschen](#adding-and-deleting-subscribers).

![](assets/s_ncs_user_services_subscriptions.png)

Die Schaltfläche **[!UICONTROL Details...]** bietet die Möglichkeit, die Eigenschaften des Abonnements für den markierten Empfänger anzuzeigen und zu ändern.

Sie können die Eigenschaften des Abonnements für einen Empfänger ändern.

![](assets/s_ncs_user_services_modify.png)

Klicken Sie zur Verfolgung der Abonnements (Anmeldungen, Abonnentenanzahl usw.) im Dashboard auf den Tab **[!UICONTROL Berichte]**. Hier können Sie außerdem Berichte archivieren und auf Verläufe zugreifen.

## Abonnenten hinzufügen und löschen {#adding-and-deleting-subscribers}

Klicken Sie im **[!UICONTROL Abonnements]**-Tab eines Dienstes auf die Schaltfläche **[!UICONTROL Hinzufügen]**. (Eine weitere Möglichkeit ist, in der Abonnentenliste einen Rechtsklick zu machen und die Option **[!UICONTROL Hinzufügen]** zu wählen.) Geben Sie den die anzumeldenden Empfänger enthaltenden Ordner an, markieren Sie die neuen Abonnenten und klicken Sie zur Bestätigung auf **[!UICONTROL OK]**.

Um Abonnenten zu entfernen, markieren Sie sie und klicken Sie auf **[!UICONTROL Löschen]**. (Sie haben auch die Möglichkeit, auf der Abonnentenliste einen Rechtsklick zu machen und die Option **[!UICONTROL Löschen]** zu wählen.)

In beiden Fällen können Sie eine Bestätigungsnachricht an die betreffenden Benutzer senden, wenn eine Versandvorlage für Abmeldungen mit dem Dienst verknüpft wurde (siehe [Informationsdienste erstellen](#creating-an-information-service)). Mit einem Warnhinweis können Sie diesen Versand validieren oder nicht validieren:

![](assets/s_ncs_user_services_update.png)

Siehe [An- und Abmeldungen](#subscription-and-unsubscription-mechanisms).

## An Abonnenten eines Service versenden {#delivering-to-the-subscribers-of-a-service}

Um einen Versand an alle Abonnenten eines bestimmten Informationsdienstes zu erstellen, muss die Zielgruppe wie nachfolgend beschrieben definiert werden:

![](assets/s_ncs_user_wizard_target_is_a_service01.png)

>[!CAUTION]
>
>Das Zielgruppen-Mapping muss **[!UICONTROL Abonnements]** sein.

Wählen Sie **[!UICONTROL Abonnenten eines Informationsdienstes]** und klicken Sie auf **[!UICONTROL Weiter]**.

![](assets/s_ncs_user_wizard_target_is_a_service02.png)

Markieren Sie nun den gewünschten Dienst und klicken Sie auf **[!UICONTROL Beenden]**.

![](assets/s_ncs_user_wizard_target_is_a_service03.png)

Im **[!UICONTROL Vorschau]**-Tab können Sie die Liste der Abonnenten des entsprechenden Informationsdienstes ansehen.

## An- und Abmeldungen {#subscription-and-unsubscription-mechanisms}

Sie haben die Möglichkeit, An- und Abmeldevorgänge sowie die Abonnentenverwaltung zu automatisieren.

>[!NOTE]
>
>Sie können neuen Abonnenten und jenen, die sich abmelden, eine Bestätigungsnachricht senden.\
>Der Inhalt dieser Nachricht wird im Informationsdienst im Abschnitt Bestätigungsnachrichten im Feld **[!UICONTROL Anmeldung]** bzw. **[!UICONTROL Abmeldung]** konfiguriert.
>
>Die Bestätigungsnachrichten werden ausgehend von den Vorlagen erstellt, die hier angegeben werden. Das Zielgruppen-Mapping der Vorlagen muss vom Typ **[!UICONTROL Abonnements]** sein.

![](assets/s_ncs_user_subscribe_confirmation.png)

### Empfänger für Informations-Services anmelden {#subscribing-a-recipient-to-a-service}

Sie haben verschiedene Möglichkeiten, um einen Empfänger für einen Dienst anzumelden:

* Dienst manuell hinzufügen. Klicken Sie im Tab **[!UICONTROL Abonnements]** des Empfängerprofils auf **[!UICONTROL Hinzufügen]** und wählen Sie den gewünschten Dienst aus.

* Melden Sie eine Gruppe von Empfangenden automatisch für diesen Service an. Die Empfängerliste kann aus einem Filtervorgang, einer Gruppe, einem Ordner, einem Import oder einer direkten Auswahl per Mausklick erstellt werden. Um diese Empfänger anzumelden, wählen Sie die Profile aus und klicken Sie mit der rechten Maustaste. Wählen Sie **[!UICONTROL Aktionen > Auswahl für einen Dienst anmelden...]** aus, wählen Sie den betreffenden Service aus und starten Sie den Prozess.
* Importieren Sie Empfängerinnen und Empfänger und abonnieren Sie sie automatisch für einen Informationsdienst. Geben Sie im letzten Schritt des Import-Assistenten den gewünschten Dienst an.

  Weitere Informationen finden Sie in [diesem Abschnitt](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (Dokumentation zu Campaign v8).

* Empfangende melden sich persönlich über ein Web-Formular an.

  Weitere Informationen finden Sie in [diesem Abschnitt](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/content/web-applications/about-web-applications){target="_blank"} (Dokumentation zu Campaign v8).

* Empfangende unter Verwendung eines Workflows mit der Aktivität **[!UICONTROL Abonnements]** anmelden.

  ![](assets/s_ncs_user_subscribe_from_wf.png)

  Workflows und deren Verwendung sind in [diesem Abschnitt](https://experienceleague.adobe.com/de/docs/campaign/automation/workflows/introduction/about-workflows){target="_blank"} (Dokumentation zu Campaign v8) beschrieben.

### Empfänger von einem Service abmelden {#unsubscribing-a-recipient-from-a-service}

#### Manuelle Abmeldung {#manual-unsubscribing}

E-Mail-Sendungen müssen per Gesetz einen Abmelde-Link enthalten. Die Empfängerinnen und Empfänger können auf diesen Link klicken, um ihr Profil zu aktualisieren und von künftigen Sendungen ausgeschlossen zu werden.

Der standardmäßige Abmelde-Link wird über die letzte Schaltfläche in der Symbolleiste des Inhaltseditors eingefügt, der im Versandassistenten bereitgestellt wird (siehe [Über die Personalisierung](about-personalization.md)). Wenn der Empfänger auf diesen Link klickt, wird das Profil in die Blockierungsliste aufgenommen (Opt-out); der Empfänger wird also von keiner Versandaktion mehr als Ziel ausgewählt.

Die Empfangenden können sich allerdings von einem Dienst abmelden, ohne sich von allen Diensten abmelden zu müssen. Um dies zu ermöglichen, können Sie ein Web-Formular verwenden (siehe [diesen Abschnitt](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/content/web-forms/adding-fields-to-a-web-form#subscription-checkboxes){target="_blank"} in der Dokumentation zu Campaign v8) oder einen personalisierten Abmelde-Link einfügen. Weiterführende Informationen dazu finden Sie in der [Dokumentation zu Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/personalize/personalization-blocks.html?lang=de){target="_blank"}.

Des Weiteren können Sie Empfangende manuell über ihr Profil abmelden. Klicken Sie hierfür auf den **[!UICONTROL Abonnements]**-Tab, markieren Sie die entsprechenden Informationsdienste und klicken Sie auf **[!UICONTROL Löschen]**.

Eine andere Möglichkeit ist die Abmeldung eines oder mehrerer Empfänger direkt im betroffenen Informationsdienst. Klicken Sie hierfür auf den **[!UICONTROL Abonnements]**-Tab des Dienstes, markieren Sie die Empfänger und klicken Sie auf **[!UICONTROL Löschen]**.

#### Automatische Abmeldung {#automatic-unsubscription}

Ein Informationsdienst kann von begrenzter Dauer sein. Die Empfängerinnen und Empfänger werden automatisch abgemeldet, wenn die Gültigkeitsdauer abgelaufen ist. Die Dauer der Gültigkeit wird auf der Registerkarte **[!UICONTROL Bearbeiten]** der Diensteigenschaften konfiguriert. Sie wird in Tagen definiert.

![](assets/s_ncs_user_services_delay.png)

Sie haben außerdem die Möglichkeit, einen Abmelde-Workflow für eine bestimmte Population zu erstellen. Gehen Sie wie oben für einen Anmelde-Workflow beschrieben vor und kreuzen Sie in der Abonnements-Aktivität die Option **[!UICONTROL Abmeldung]** an. Siehe [Empfänger für Informationsdienste anmelden](#subscribing-a-recipient-to-a-service).

### Abonnement-Verfolgung {#subscriber-tracking}

Auf der Registerkarte **[!UICONTROL Dashboard]** stehen Berichte zur Verfügung, die es ermöglichen, An- und Abmeldungen zu verfolgen.

![](assets/s_ncs_user_services_report.png)
