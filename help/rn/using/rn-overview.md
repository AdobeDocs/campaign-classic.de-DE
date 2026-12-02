---
product: campaign
title: Erste Schritte mit Upgrades
description: Weiterführende Informationen zu Campaign Classic-Upgrades
feature: Release Notes
role: User
level: Beginner
exl-id: 7a05fdff-8f9d-4e8d-812e-0f1509db5499
TQID: 'https://experienceleague.adobe.com/xs5sqsIqs9u-a9TrKo5EgFIpNTtxhy8y0-YIlDyUxp0'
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
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: e737155048b50f18207ab7d2f3dfd4a4b0d48557
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 99%
---
# Versionsaktualisierungen {#rn-overview}

Adobe Campaign Classic veröffentlicht regelmäßig Produktaktualisierungen, die neue Funktionen und Fehlerkorrekturen beinhalten und die Performance, Sicherheit und Benutzerfreundlichkeit verbessern. Diese Aktualisierungen werden als **Produkt-Builds** veröffentlicht. Detaillierte Informationen zu den einzelnen neuen Builds finden Sie in den [Versionshinweisen](latest-release.md).

<!--
## Product versions

For Campaign, the version naming is the following:

1. Campaign Major version are v7 and v8.
1. A Minor version is a sub-version of a Major version. For example: v7.3, v7.4.
1. A Patch version is a post-release fix. For example: v7.3.2, v7.3.3.


Aligned with this naming, Campaign has 3 types of upgrades:

1. Major Upgrades - A major upgrade is an upgrade to a new version of Adobe Campaign (ex: v7 to v8)
1. Minor Upgrades - A minor upgrade brings new features, enhancements and fixes (ex: 7.4.X to 7.5.X)
1. Patch Upgrades - A patch upgrade includes fixes only (ex: 8.5.1 to 8.5.2)
-->

## Veröffentlichungsstatus {#rn-statuses}

Jeder neue Build weist einen Status auf, der durch eine bestimmte Farbe in den [Versionshinweisen](latest-release.md) gekennzeichnet ist.

| Status | Beschreibung |
|---|---|
| [!BADGE Allgemeine Verfügbarkeit]{type=Positive} | Aktueller stabiler Build, in der Produktion validiert und von Adobe empfohlen. |
| [!BADGE Eingeschränkte Verfügbarkeit]{type=Informative} | Bereitstellung nur auf Anfrage. |
| [!BADGE Veraltet]{type=negative} | Keine Bereitstellung. Keine Fehlerbehebung. Bestehende Implementierungen müssen aktualisiert werden. |

## Versionszyklus {#rn-cycle}

Adobe Campaign wird regelmäßig aktualisiert. Dieser regelmäßige Aktualisierungsrhythmus zielt darauf ab, Ihnen die neuesten und besten Funktionen bereitzustellen, Ihre Umgebung sicher zu halten und Ihr Produkterlebnis zu verbessern.

Deshalb ist es essenziell, dass Sie **den aktuellen stabilen Build** von Adobe Campaign verwenden. Dadurch wird auch Ihr Support-Erlebnis verbessert, da das Erkennen, Reproduzieren und Beheben eines Problems in einem kürzlich erstellten Build normalerweise viel schneller erfolgt. Außerdem wurden viele potenzielle Probleme bereits in den letzten Builds behoben.

>[!NOTE]
>
> Jeder Build ist kumulativ: Neben den eigenen Änderungen sind auch alle Funktionen, Verbesserungen und Fehlerbehebungen aus früheren Builds derselben Version enthalten. Sie müssen nicht jeden dazwischen veröffentlichten Build installieren, um von früheren Fehlerbehebungen zu profitieren – durch die Installation des neuesten Builds erhalten Sie alle Aktualisierungen aus früheren Builds.

Wenn Sie als Kundin oder Kunde gehostet werden, profitieren Sie automatisch, ohne eigene Aktionen, von Aktualisierungen mit dem neuesten stabilen Build. Weitere Informationen finden Sie im [Abschnitt zur jährlichen Aktualisierung](#yearly-upgrade). Wenn Sie von einem alten Build migrieren, empfiehlt Adobe, zunächst eine Aktualisierung auf diesen Build durchzuführen.

## Hotfixes {#hotfixes}

In Ausnahmefällen kann Adobe zum Beheben eines Problems einen kundenspezifischen Hotfix bereitstellen, bevor eine Fehlerbehebung in einer Standardversion verfügbar ist. Hotfix-Anfragen werden von Fall zu Fall geprüft und sind nicht Teil des standardmäßigen Veröffentlichungszyklus.

Hotfix-Anfragen sollten über die Adobe-Kundenunterstützung gestellt werden. Wenn eine Genehmigung erteilt wird, wird ein Hotfix für die betroffene Kundin bzw. den betroffenen Kunden und den entsprechenden Produkt-Build vorbereitet. Bei einem Hotfix handelt es sich nicht um eine allgemeine Version für alle Kundinnen und Kunden. Nach einer Prüfung kann Adobe zulassen, dass er für andere betroffene freigegebn wirdfreizugeben.

Hotfix-Details werden bei Bereitstellung des Hotfixes möglicherweise nicht in den öffentlichen Versionshinweisen aufgeführt. Adobe kann einen Hotfix zu einem späteren Zeitpunkt in eine Standardversion für die jeweilige Version aufnehmen. Aufnahme und Zeitpunkt sind nicht garantiert. Informationen zu den in den einzelnen Standardversionen enthaltenen Änderungen finden Sie in den Versionshinweisen.

Dieser kundenspezifische Hotfix-Prozess ist getrennt von der oben beschriebenen Richtlinie für kritische Sicherheits-Patches, die besagt, dass Adobe kritische Sicherheits-Patches ohne vorherige Ankündigung auf gehostete Umgebungen anwenden kann.

### Sicherheits-Patches für gehostete Umgebungen {#security-patching}

Zum Schutz der Integrität gehosteter Umgebungen behält sich Adobe das Recht vor, jederzeit und ohne vorherige Ankündigung kritische Sicherheits-Patches anzuwenden, um Schwachstellen so schnell wie möglich zu beheben. Diese Patches werden ohne Service-Unterbrechung bereitgestellt. Diese Vorgehensweise entspricht den Sicherheits- und Governance-Standards von Adobe, wonach die Dringlichkeit der Behebung einer kritischen Sicherheitslücke Vorrang vor einer Vorabmitteilung hat.

## Empfehlungen {#rn-recommendations}

Um eine stabile Konfiguration sicherzustellen, empfiehlt Adobe, **denselben Build** auf allen Servern zu installieren, die dieselbe Client-Konfiguration besitzen.

Außerdem muss sich die Client-Konsole, sofern in den [Versionshinweisen](latest-release.md) nicht anders angegeben, auf **demselben Build** wie die Server-Instanz befinden.

Um Ihre Implementierung auf dem neuesten Stand zu halten, lesen Sie bei jeder neuen Version die Seiten [Eingestellte und entfernte Funktionen](../../rn/using/deprecated-features.md) und [Kompatibilitätsmatrix](../../rn/using/compatibility-matrix.md).

## Upgrade-Prozess{#process-upgrade}

Gehostete Managed Services- oder Hybrid-Kundschaft kann sich für ein Upgrade ihrer Umgebung an die Adobe-Kundenunterstützung wenden.

On-Premise-Benutzende können das Upgrade selbst durchführen. Laden Sie dazu den [neuesten stabilen Build (GA) herunter](https://experience.adobe.com/#/downloads/content/software-distribution/de/campaign.html) und aktualisieren Sie alle Ihre Umgebungen.

Erfahren Sie mehr über den [Upgrade-Prozess](../../production/using/build-upgrade.md) und lesen Sie die [häufig gestellten Fragen zu Build-Upgrades](../../platform/using/faq-build-upgrade.md).

## Jährliche Aktualisierung {#yearly-upgrade}

Adobe ist bestrebt, Ihnen mit unseren Software-Lösungen das bestmögliche Erlebnis und den optimalen Nutzen zu bieten. Adobe stellt sicher, dass Sie Zugriff auf die aktuellen Versionen der in unseren Lösungen verwendeten Technologien haben.

Adobe Campaign Classic verwendet spezielle Technologien, um Mehrwert zu erzielen. Diese Kombination von Technologien erfordert eine regelmäßige Aktualisierung Ihrer Campaign Classic-Instanzen, um sicherzustellen, dass Sie die jeweils aktuellen Versionen verwenden und über maximale Sicherheit, Stabilität und Performance verfügen.

Als gehosteter Benutzer erhalten Sie automatisch das Upgrade mit dem aktuellen GA-Build, ohne dass Sie aktiv werden müssen. Weitere Informationen finden Sie in den häufig gestellten Fragen weiter unten.

### Warum benötigt mein Unternehmene Organisation dieses Upgrade?

Gehostete Kundschaft wird von Adobe direkt benachrichtigt, wenn festgestellt wird, dass eine oder mehrere der mit Campaign Classic verbundenen Technologien aktualisiert werden müssen und die Infrastruktur ein Upgrade auf den aktuellen Build (z. B. von v7.2.1 auf v7.3.3) und/oder die aktuelle Version (z. B. von v7 auf v8) benötigt.

Wenn Sie als On-Premise- oder Hybrid-Kundin oder -Kunde mit einem älteren Build arbeiten, empfiehlt Ihnen Adobe, zum aktuellen stabilen Build (GA) zu wechseln.

Dadurch wird sichergestellt, dass Ihr Konto vor Sicherheitslücken geschützt ist und die aktuelle Technologie verwendet wird. Außerdem wird Ihr Konto durch dieses Upgrade in Zukunft auf einfachere, regelmäßige Upgrades vorbereitet, die weniger manuelle Arbeit und Eingriffe erfordern.

### Wie sieht das Verfahren und der Zeitplan für dieses Upgrade aus?

Das Adobe-Team begleitet Ihr Unternehmen durch diesen Prozess.

Zur Unterstützung wurde ein Team aus engagierten Mitarbeitenden der Kundenunterstützung, Produkt-Managern und -Managerinnen, Ingenieuren und Ingenieurinnen, TechOps-Spezialisten und -Spezialistinnen sowie Produktberatenden zusammengestellt, um ein möglichst reibungsloses Erlebnis zu gewährleisten.

### Vorteile

<tr>
  <td>
      <img alt="Sicherheit" src="assets/do-not-localize/security.png"/>
    <div>
    <strong>Verbesserte Sicherheit</strong>
    </div>
    <ul>
    <li>Eine Kombination von Technologien, die bei Adobe Campaign Classic zum Einsatz kommen, sorgen gemeinsam für einen Mehrwert.</li>
    <li>Alle Instanzen müssen aktualisiert werden, um die nötige Sicherheit zu gewährleisten.</li>
    <li>Sicherheit erfordert ständige Überwachung und vorausschauende Wartung.</li>
    <li>Sicherheitsrisiken sind allgegenwärtig und können nicht ignoriert werden. Jedes Upgrade von Campaign Classic verbessert die Sicherheit.</li>
    </ul>
  </td>

<td>
      <img alt="Support" src="assets/do-not-localize/support.png" />
    <div>
    <strong>Verbesserter Support</strong>
    </div>
    <ul>
    <li>Die meisten kritischen Probleme werden mit Upgrades behoben und können so vermieden werden.</li>
    <li>Regelmäßige Upgrades tragen dazu bei, Schwierigkeiten zu beseitigen und dadurch die Effizienz zu steigern.</li>
    <li>Der Bedarf an Kundenunterstützung wird reduziert, was schnellere Lösungen und mehr Zeit für Probleme ermöglicht, die nicht mit Upgrades in Verbindung stehen.</li>
    </ul>
  </td>
</tr>

<tr>
  <td>
      <img alt="Wartung" src="assets/do-not-localize/maintenance.png"/>
    <div>
    <strong>Verbesserte Wartung und Stabilität</strong>
    </div>
    <ul>
    <li>Im Laufe der Zeit ermittelt das Adobe Campaign-Team Möglichkeiten zur Verbesserung der Stabilität und Leistung des Produkts sowie zur Behebung bekannter Probleme.</li>
    <li>Durch das Upgrade wird Ihre Instanz mit diesen Verbesserungen auf den neuesten Stand gebracht. Außerdem werden damit häufige Schwierigkeiten von Organisationen beseitigt, deren Campaign Classic-Instanzen schnell anwachsen und deren Struktur eine hohe Komplexität aufweist.</li>
    <li>Verbesserungen im gesamten Technologie-Stack von Campaign Classic werden sowohl dem Marketing- als auch dem IT-Team Ihres Unternehmens zugutekommen.</li>
    </ul>
  </td>

<td>
      <img alt="Build-Upgrade" src="assets/do-not-localize/upgrades.png" />
    <div>
    <strong>Einfachere Upgrades</strong>
    </a>
    </div>
    <ul>
    <li>Der Aufwand und die Komplexität eines Upgrades Ihrer Campaign Classic-Instanz steigen mit dem Abstand zwischen zwei Versionen.</li>
    <li>Je länger Ihr Unternehmen wartet, desto komplexer ist das Upgrade (und desto mehr Sicherheitsrisiken sind Sie ausgesetzt).</li>
    <li>Regelmäßige Aktualisierungen verringern Ausfallzeiten und das Risiko einer Regression.</li>
    </ul>
  </td>
</tr>
</table>

## Zusätzliche Ressourcen{#support}

* [Finden Sie Ihre Campaign-Version](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)
* [Hilfe und Support](../../campaign-classic-home.md)
* [Control Panel-Versionen](https://experienceleague.adobe.com/docs/control-panel/using/release-notes.html?lang=de)
* [Eingestellte und entfernte Funktionen](../../rn/using/deprecated-features.md)
* [Häufig gestellte Fragen zur Build-Aktualisierung](../../platform/using/faq-build-upgrade.md)

Um über neue Versionen der [!DNL Adobe CX Enterprise]-Lösung informiert zu bleiben, abonnieren Sie das [Prioritätsprodukt-Update von Adobe](https://www.adobe.com/de/subscription/priority-product-update.html).
