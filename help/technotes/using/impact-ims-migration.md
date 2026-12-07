---
title: Aktualisieren der Campaign-Benutzeroberfläche nach IMS-Migration
description: Informationen zur Aktivierung der Auswirkungen der Adobe-Identitäts-Management-System-Migration auf die Benutzeroberfläche
exl-id: 8b13fe4d-d8d3-43b3-bbe4-c8c5574f585a
TQID: 'https://experienceleague.adobe.com/RkgX2M0BnO5pjgI7oAp7NlycXY551manwFHhcA1LMjw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: a39dbcf0-89cb-4765-9bcb-cf9dfbe2875f
    internal-label: Troubleshooting
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3e213ecc670d5a3cb8299c092ccbb5303858327d
workflow-type: tm+mt
source-wordcount: '463'
ht-degree: 100%
---
# Aktualisieren der Campaign-Benutzeroberfläche nach IMS-Migration {#impact-ims-migration}

Nachdem Sie [Ihre technischen Campaign- Benutzenden in die Developer Console migriert](ims-migration.md) und [auf IMS für die Endbenutzer-Authentifizierung](migrate-users-to-ims.md) umgestellt haben, besteht der letzte Schritt darin, die Benutzeroberfläche und die API-Einschränkungen zu aktivieren, um Optionen und Fähigkeiten zu entfernen, die für die native Authentifizierung spezifisch sind. Dieses Update ist ab Campaign v7.4.1 verfügbar.

## Aktivieren von IMS-Einschränkungen {#ims-restrictions}

Um Ihre Migration zum Adobe Identify Management System (IMS) abzuschließen, müssen Sie die Erstellung neuer nativer Benutzender, die Anmeldung nativer Benutzender und den API-Zugriff für native Benutzende blockieren. Ihre Umgebung ist dann gesichert und standardisiert.

Benutzende von Managed Cloud Services und gehostete Benutzende sollten sich an Adobe wenden, um diese Einschränkung und die damit verbundenen Updates in der Benutzeroberfläche des Produkts aktivieren zu lassen.

On-Premise-/Hybrid-Benutzende müssen die folgenden Schritte ausführen:

1. Navigieren Sie zum Abschnitt `<imsConfig>` Ihrer Instanzkonfigurationsdatei.
1. Um die UI-Einschränkungen zu aktivieren, aktualisieren Sie die Option `nonIMSOperatorMgmtInClientConsoleRestricted` innerhalb des Elements `nonIMSOperatorMgmtInClientConsole` zu `true`, wie unten dargestellt:


   ```xml
   <serverConf>
   <shared>
       <imsConfig>
           <nonIMSOperatorMgmtInClientConsole nonIMSOperatorMgmtInClientConsoleRestricted="true"/>
       </imsConfig>
   </shared>
   </serverConf>
   ```

1. Um die API-Einschränkungen zu aktivieren, aktualisieren Sie die Option `disableAPI` innerhalb des Elements `nonIMSAuthnAPI` zu `true`, wie unten dargestellt:

   ```xml
   <serverConf>
   <shared>
       <imsConfig>
           <nonIMSAuthnAPI disableAPI="true">
               ...
           </nonIMSAuthnAPI>
       </imsConfig>
   </shared>
   </serverConf>
   ```

Beachten Sie, dass einige Benutzende mit einer nativen Authentifizierung eine Verbindung zu Adobe Campaign herstellen dürfen. Diese technischen Benutzenden sind standardmäßig aktiviert und dürfen nicht geändert werden. Um diese Ausnahme zu ermöglichen, werden diese technischen Benutzenden standardmäßig der Zulassungsliste hinzugefügt. Sie finden diese Liste im Abschnitt `<imsConfig>` Ihrer Instanzkonfigurationsdatei unter der Option `allowOperator` innerhalb des Elements `nonIMSAuthnAPI`.

```xml
<serverConf>
  <shared>
    <imsConfig>
        <nonIMSAuthnAPI disableAPI="true">
            <allowOperator name="admin"/>
            <allowOperator name="aemserver"/>
            <allowOperator name="campaign-loginmonitor"/>
            <allowOperator name="internal|monitoring"/>
        </nonIMSAuthnAPI>
    </imsConfig>
  </shared>
</serverConf>
```

Wenn Sie neue Benutzende zur Zulassungsliste hinzufügen müssen, fügen Sie ein neues `allowOperator`-Element mit dem Namen der Person hinzu. Wenn Sie beispielsweise neue Benutzende mit dem Namen `test` hinzufügen möchten, aktualisieren Sie diesen Abschnitt wie folgt:

```xml
<serverConf>
  <shared>
    <imsConfig>
        <nonIMSAuthnAPI disableAPI="true">
            <allowOperator name="admin"/>
            <allowOperator name="aemserver"/>
            <allowOperator name="campaign-loginmonitor"/>
            <allowOperator name="internal|monitoring"/>
            <allowOperator name="test"/>
        </nonIMSAuthnAPI>
    </imsConfig>
  </shared>
</serverConf>
```

## Auswirkungen auf die Benutzeroberfläche {#ims-impacts}

Sobald die Migration abgeschlossen und die Einschränkungen wie unten beschrieben angewendet wurden, werden die im Folgenden aufgeführten Änderungen auf das Produkt und seine Benutzeroberfläche angewendet.

### Benutzerverwaltung {#manage-admin}

Sie können Benutzende mit nativer Authentifizierung nicht mehr über die Client-Konsole erstellen, bearbeiten, aktualisieren oder löschen.

Daher wurden diese Aktionen in der Client-Konsole deaktiviert.

Die Administration der Benutzenden erfolgt zentral in der Adobe Admin Console. Die folgenden Aufgaben werden nun ausschließlich über diese Konsole verwaltet. Informationen zum Erstellen von Benutzenden und Zuweisen von Berechtigungen finden Sie in der [Dokumentation zu Campaign v8](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/admin/permissions/manage-permissions){target="_blank"}.

### Nicht verfügbare Optionen {#unavailable-migration}

Nach der Migration sind die folgenden Aufgaben nicht mehr in der Client-Konsole verfügbar:

* Verwenden Sie die [Option „Ausgewählte Zeilen zusammenführen“](../../platform/using/updating-data.md#merge-data), um Benutzende zusammenzuführen.

* Aktualisieren Sie die folgenden Felder für Ihre Benutzenden:
  * Name
  * Passwort
  * Titel
  * E-Mail

* [Zurücksetzen des Campaign-Passworts](../../production/using/lost-password.md)

* Bearbeiten der XML-Quelle der Benutzenden

* Duplizieren von Benutzenden.


>[!MORELIKETHIS]
>
>* [Migration von Endbenutzenden zu IMS](migrate-users-to-ims.md)
>* [Migration von technischen Benutzenden zur Adobe Developer Console](ims-migration.md)
>* [Neueste Versionshinweise zu Adobe Campaign Classic v7](../../rn/using/latest-release.md)
>* [Was ist das Identitäts-Management-System (IMS) von Adobe?](https://helpx.adobe.com/de/enterprise/using/identity.html){target="_blank"}
