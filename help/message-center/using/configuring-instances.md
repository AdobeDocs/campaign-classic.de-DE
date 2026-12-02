---
product: campaign
title: Konfigurieren von Instanzen
description: Erfahren Sie, wie Sie die Kontroll- und Ausführungsinstanzen für Transaktionsnachrichten in Adobe Campaign Classic konfigurieren
feature: Transactional Messaging, Message Center
audience: message-center
content-type: reference
topic-tags: instance-configuration
exl-id: 23a384d1-27ce-46c2-98c3-0fb60a5c50ee
TQID: 'https://experienceleague.adobe.com/e4mk1nx7CoqoUJv39nnr5ynkz629kEzR3jdP-lyMUzA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: 6d358f27-4f3c-5ddf-9159-05192e672ba7
    internal-label: Message Center
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9753491edbeba9df2c0a9dcf53b3bd5ea87c32ca
workflow-type: ht
source-wordcount: '1347'
ht-degree: 100%
---
# Konfiguration von Instanzen {#creating-a-shared-connection}



Zur Nutzung der Transaktionsnachrichten-Funktionen müssen Sie die Kontroll- und Ausführungsinstanzen konfigurieren. Sie können dazu Folgendes verwenden:
* [Eine Kontrollinstanz](#control-instance), die mit einer oder mehreren Ausführungsinstanzen verknüpft ist
* [Mehrere Kontrollinstanzen](#using-several-control-instances), die mit mehreren Ausführungsinstanzen verknüpft sind

>[!IMPORTANT]
>
>Schema-Erweiterungen, die sich auf die von den [technischen Message-Center-Workflows](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/config/settings/transactional-msg-settings#technical-workflows){target="_blank"} (Dokumentation zu Campaign v8) verwendeten Ressourcen auf Steuerungs- oder Ausführungsinstanzen auswirken, müssen auf den anderen vom Modul für Transaktionsnachrichten verwendeten Instanzen dupliziert werden.

Außerdem müssen Sie die Ausführungsinstanz(en) angeben und mit der/den Kontrollinstanz(en) verbinden.

Alle Schritte für die Konfiguration und Verbindung der Kontroll- und Ausführungsinstanzen erforderlichen Schritte werden im vorliegenden Abschnitt beschrieben.

>[!IMPORTANT]
>
>Die Kontrollinstanz und die Ausführungsinstanz(en) müssen auf unterschiedlichen Computern installiert werden. Sie können nicht dieselbe Campaign-Instanz verwenden.

## Kontrollinstanz konfigurieren {#control-instance}

Um die Kontrollinstanz mit den Ausführungsinstanzen zu verbinden, müssen Sie zunächst ein externes Konto vom Typ **[!UICONTROL Ausführungsinstanz]** **auf der Kontrollinstanz** erstellen und konfigurieren. Auf diese Weise ist es möglich, Transaktionsnachrichtenvorlagen nach ihrer [Veröffentlichung](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/send/real-time/transactional-template#publish-message-template){target="_blank"} (Dokumentation zu Campaign v8) auf den Ausführungsinstanzen bereitzustellen.

Wenn Sie mehrere Ausführungsinstanzen verwenden, müssen Sie so viele externe Konten erstellen, wie Sie Ausführungsinstanzen haben.

>[!NOTE]
>
>Wenn Ausführungsinstanzen von mehreren Kontrollinstanzen verwendet werden, können die Daten nach Ordner und Benutzer unterteilt werden. Weiterführende Informationen hierzu finden Sie unter [Mehrere Kontrollinstanzen verwenden](#using-several-control-instances).

### Externes Konto erstellen

>[!NOTE]
>
>Die folgenden Schritte müssen **auf der Kontrollinstanz** ausgeführt werden.

Gehen Sie wie folgt vor, um ein externes Konto vom Typ **[!UICONTROL Ausführungsinstanz]** zu erstellen:

1. Gehen Sie in den Knoten **[!UICONTROL Administration > Plattform > Externe Konten]** des Explorers.
1. Klicken Sie mit der rechten Maustaste auf eins der standardmäßig mit Adobe Campaign gelieferten externen Konten vom Typ Ausführungsinstanz und wählen Sie im Kontextmenü **[!UICONTROL Duplizieren]** aus .

   ![](assets/messagecenter_create_extaccount_001.png)

1. Ändern Sie bei Bedarf den Titel des Kontos.

   ![](assets/messagecenter_create_extaccount_002.png)

1. Kreuzen Sie die Option **[!UICONTROL Aktiviert]** an, um das Konto in Betrieb zu nehmen.

   ![](assets/messagecenter_create_extaccount_003.png)

1. Geben Sie die Adresse des Servers an, auf dem die Ausführungsinstanz installiert ist.

   ![](assets/messagecenter_create_extaccount_004.png)

1. Das Konto muss dem Message Center Agent entsprechen, der im Benutzerordner definiert wurde. Standardmäßig handelt es sich um das Konto **[!UICONTROL mc]** .

   ![](assets/messagecenter_create_extaccount_005.png)

1. Geben Sie das im entsprechenden Profil definierte Passwort an.

   >[!NOTE]
   >
   >Um zu vermeiden, bei jeder Verbindung mit der Instanz ein Passwort angeben zu müssen, können Sie die IP-Adresse der Kontrollinstanz in der Ausführungsinstanz angeben. Weiterführende Informationen hierzu finden Sie unter [Ausführungsinstanzen konfigurieren](#execution-instance).

1. Geben Sie die von der Ausführungsinstanz zu verwendende Verbindungsmethode an. Die Ausführungsinstanz leitet die abgerufenen Daten an die Kontrollinstanz weiter, um die Transaktionsnachrichten- und Ereignisverläufe anzureichern.

   ![](assets/messagecenter_create_extaccount_007.png)

   Der Datenabruf erfolgt entweder über einen Webdienst, der einen HTTP/HTTPS-Zugriff verwendet, oder über das Modul Federated Data Access (FDA).

   >[!NOTE]
   >
   >Beachten Sie, dass bei Verwendung von FDA über HTTP nur Ausführungsinstanzen mit einer PostgreSQL-Datenbank unterstützt werden. MSSQL- oder Oracle-Datenbanken werden nicht unterstützt.

   Die zweite Methode (FDA) wird empfohlen, wenn die Kontrollinstanz direkten Zugriff auf die Datenbank der Ausführungsinstanzen hat. Ist das nicht der Fall, wählen Sie den Web-Dienstzugriff aus. Für das FDA-Konto ist dasjenige anzugeben, das der Verbindung für die Datenbanken der verschiedenen Ausführungsinstanzen entspricht, die auf der Kontrollinstanz erstellt wurden.

   ![](assets/messagecenter_create_extaccount_008.png)

   Weiterführende Informationen zum Federated Data Access (FDA) finden Sie in [diesem Abschnitt](../../installation/using/about-fda.md).

1. Klicken Sie auf **[!UICONTROL Verbindung testen]**, um zu überprüfen, ob die Verbindung zwischen Kontrollinstanz und Ausführungsinstanz hergestellt werden kann.

   ![](assets/messagecenter_create_extaccount_006.png)

Wiederholen Sie diese Schritte bei Verwendung mehrerer Ausführungsinstanzen, um die gleiche Zahl an externen Konten zu erstellen, wie Sie Ausführungsinstanzen haben.

### Ausführungsinstanzen identifizieren {#identifying-execution-instances}

Jeder Ausführungsinstanz muss eine eindeutige Kennung zugewiesen werden, damit der Verlauf der einzelnen Ausführungsinstanzen bei der Anzeige auf der Kontrollinstanz unterschieden werden kann.

Diese Kennung kann den einzelnen Ausführungsinstanzen **manuell** zugeordnet werden. In diesem Fall muss dieser Schritt **für jede Ausführungsinstanz** ausgeführt werden. Verwenden Sie dazu den Bereitstellungsassistenten wie im Folgenden beschrieben:

1. Öffnen Sie den Bereitstellungassistenten auf einer Ausführungsinstanz.
1. Rufen Sie das Fenster **[!UICONTROL Message Center]** auf.
1. Weisen Sie der Instanz die ausgewählte Kennung zu.

   ![](assets/messagecenter_id_execinstance_001.png)

1. Wiederholen Sie die obigen Schritte für jede Ausführungsinstanz.

Die Kennung kann auch **automatisch** zugeordnet werden. Rufen Sie dazu die **Kontrollinstanz** auf und klicken Sie auf die Schaltfläche **[!UICONTROL Verbindung initialisieren]**.

![](assets/messagecenter_create_extaccount_006bis.png)

## Ausführungsinstanzen konfigurieren {#execution-instance}

>[!NOTE]
>
>Die nachfolgenden Schritte müssen **auf der/den Ausführungsinstanz(en)** ausgeführt werden.

Gehen Sie wie folgt vor, um die Ausführungsinstanz(en) mit der Kontrollinstanz zu verbinden.

Damit die Kontrollinstanz eine Verbindung zur Ausführungsinstanz herstellen kann, ohne ein Passwort angeben zu müssen, geben Sie einfach die IP-Adresse der Kontrollinstanz im Abschnitt &quot;Zugriffsberechtigungen&quot; im **Message Center** ein. Leere Passwörter sind jedoch standardmäßig nicht erlaubt.

Um ein leeres Passwort zu verwenden, wechseln Sie zu den Ausführungsinstanzen und definieren Sie eine Sicherheitszone, die auf die IP-Adresse des Informationssystems beschränkt ist, das die Ereignisse bereitstellt. Diese Sicherheitszone muss leere Passwörter zulassen und `<identifier> / <password>`-Typverbindungen akzeptieren. Weiterführende Informationen hierzu finden Sie in [diesem Abschnitt](../../installation/using/security-zones.md).

>[!NOTE]
>
>Wenn Ausführungsinstanzen von mehreren Kontrollinstanzen verwendet werden, können die Daten nach Ordner und Benutzer unterteilt werden. Weiterführende Informationen hierzu finden Sie unter [Mehrere Kontrollinstanzen verwenden](#using-several-control-instances).

1. Rufen Sie auf einer Ausführungsinstanz den Benutzerordner über **[!UICONTROL Administration > Zugriffe > Benutzer]** auf.
1. Wählen Sie den **Message Center Agent** aus.

   ![](assets/messagecenter_operator_001.png)

1. Gehen Sie in den Tab **[!UICONTROL Bearbeiten]**, klicken Sie auf **[!UICONTROL Zugriffsberechtigungen]** und anschließend auf den Link **[!UICONTROL Zugriffsparameter bearbeiten...]**.

   ![](assets/messagecenter_operator_002.png)

1. Klicken Sie im Fenster **[!UICONTROL Zugriffsparameter]** auf den Link **[!UICONTROL Maske vertrauenswürdiger IPs hinzufügen]** und fügen Sie die IP der Kontrollinstanz hinzu.

   ![](assets/messagecenter_operator_003.png)

Wenn Sie mehrere Ausführungsinstanzen verwenden, wiederholen Sie diese Schritte für die einzelnen Ausführungsinstanzen.

## Mehrere Kontrollinstanzen verwenden {#using-several-control-instances}

Sie können einen Ausführungs-Cluster für verschiedene Kontrollinstanzen freigeben. Dieser Architekturtyp erfordert die folgende Konfiguration.

Nehmen wir an, Ihr Unternehmen verwaltet zwei Marken mit jeweils einer eigenen Kontrollinstanz: **Kontrolle 1** und **Kontrolle 2**. Außerdem gehen wir in diesem Beispiel von zwei Ausführungsinstanzen aus. Entsprechend müssen Sie für jede Kontrollinstanz einen eigenen Message Center-Benutzer eingeben: einen **mc1**-Benutzer für die Instanz **Kontrolle 1** und einen **mc2**-Benutzer für die Instanz **Kontrolle 2**.

Erstellen Sie im Baum aller Ausführungsinstanzen einen Ordner pro Benutzer (**Ordner 1** und **Ordner 2**) und beschränken Sie den Datenzugriff der einzelnen Benutzer auf den jeweiligen Ordner.

### Kontrollinstanzen konfigurieren {#configuring-control-instances}

>[!NOTE]
>
>Die nachfolgenden Schritte müssen **auf den Kontrollinstanzen** ausgeführt werden.

1. Erstellen Sie auf der Kontrollinstanz **Kontrolle 1** für jede Ausführungsinstanz ein externes Konto und geben Sie den **mc1**-Benutzer in die einzelnen externen Konten ein. Anschließend wird der **mc1**-Benutzer für alle Ausführungsinstanzen erstellt (siehe [Ausführungsinstanzen konfigurieren](#configuring-execution-instances)).

   ![](assets/messagecenter_multi_control_1.png)

1. Erstellen Sie auf der Kontrollinstanz **Kontrolle 2** für jede Ausführungsinstanz ein externes Konto und geben Sie den **mc2**-Benutzer in die einzelnen externen Konten ein. Anschließend wird der **mc2**-Benutzer für alle Ausführungsinstanzen erstellt (siehe [Ausführungsinstanzen konfigurieren](#configuring-execution-instances)).

   ![](assets/messagecenter_multi_control_2.png)

   >[!NOTE]
   >
   >Weiterführende Informationen dazu, wie Sie eine Kontrollinstanz konfigurieren, finden Sie in [diesem Abschnitt](#control-instance).

### Ausführungsinstanzen konfigurieren {#configuring-execution-instances}

>[!NOTE]
>
>Die nachfolgenden Schritte müssen **auf den Ausführungsinstanzen** ausgeführt werden.

Damit mehrere Kontrollinstanzen verwendet werden können, muss diese Konfiguration auf ALLEN Ausführungsinstanzen ausgeführt werden.

1. Erstellen Sie im Knoten **[!UICONTROL Administration > Betreibung > Message Center]** einen Ordner pro Benutzer: **Ordner 1** und **Ordner 2**. Weitere Informationen zu Ordnern und Ansichten finden Sie in der [Dokumentation zu Campaign v8 (Konsole)](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/config/configuration/folders-and-views){target=_blank}.

   ![](assets/messagecenter_multi_control_3.png)

1. Erstellen Sie die Benutzer **mc1** und **mc2**, indem Sie den standardmäßig vorhandenen Message Center-Benutzer **mc** duplizieren. Die Erstellung von Benutzern wird in [diesem Abschnitt](../../platform/using/access-management-operators.md) detailliert beschrieben.

   ![](assets/messagecenter_multi_control_4.png)

   >[!NOTE]
   >
   >Die Benutzenden **mc1** und **mc2** müssen über Berechtigungen des Typs **[!UICONTROL Message Center Ausführung]** verfügen und dürfen über keinen Zugriff auf die Client-Console von Adobe Campaign verfügen. Eine Benutzerin bzw. ein Benutzer muss immer mit einer Sicherheitszone verknüpft sein. Weiterführende Informationen hierzu finden Sie in [diesem Abschnitt](../../installation/using/security-zones.md).

1. Kreuzen Sie für jeden Benutzer die Option **[!UICONTROL Beschränken auf Daten in den Unterordnern von]** an und wählen Sie den dem jeweiligen Benutzer entsprechenden Ordner aus (**Ordner 1** für den Benutzer **mc1** und **Order 2** für den Benutzer **mc2**).

   ![](assets/messagecenter_multi_control_5.png)

1. Weisen Sie jedem Benutzer Lese- und Schreibberechtigungen für seinen Ordner zu. Klicken Sie dazu mit der rechten Maustaste auf den Ordner und wählen Sie **[!UICONTROL Eigenschaften]**. Wählen Sie dann die **[!UICONTROL Sicherheit]** und fügen Sie den entsprechenden Operator hinzu (**mc1** für **Ordner 1** und **mc2** für **Ordner 2**). Stellen Sie sicher, dass die Zugriffsberechtigungen **[!UICONTROL Daten lesen/speichern]** ausgewählt sind.

   ![](assets/messagecenter_multi_control_6.png)
