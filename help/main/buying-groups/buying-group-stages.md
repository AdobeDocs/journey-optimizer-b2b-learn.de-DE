---
title: Käufergruppenphasen
description: Erfahren Sie, wie der Kauf von Gruppenphasen in Adobe [!DNL Journey Optimizer B2B Edition] funktioniert, von der Überprüfung und Konfiguration eines Stadienmodells bis zur Verwendung von Stadien in Account Journey.
feature: Buying Groups
role: User
level: Beginner
doc-type: Feature Video
duration: 569
last-substantial-update: 2026-12-07
jira: KT-17438
exl-id: 413980c6-9705-4bc6-a0f1-61605719db37
source-git-commit: 7fea80b4bc5df7814e36b0770a38974f73c784b7
workflow-type: tm+mt
source-wordcount: '483'
ht-degree: 1%
---
# Käufergruppenphasen

Erfahren Sie, wie in [!DNL Adobe Journey Optimizer B2B Edition] Käufergruppen-Stadien der Fortschritt bei einem Kauf verfolgt wird. In einem Schritt wird beschrieben, wo sich eine Gruppe in ihrem Entscheidungsprozess befindet, und nicht, wie viele Rollen besetzt sind. Eine komplette Einkaufsgruppe kann immer noch früh in ihrer Entscheidung sein.

Dieses Tutorial richtet sich an Marketing-Fachleute, die einen gemeinsamen Lebenszyklus mit dem Vertrieb abstimmen und die Progression von Einkaufsgruppen verwenden möchten, um Account-Journey zu leiten.

>[!VIDEO](https://video.tv.adobe.com/v/3509253/?learn=on&enablevpops)

>[!NOTE]
>
>Das Video überprüft ein vorhandenes Live-Modell und erläutert anhand von Dokumentations-Screenshots die Einrichtung und die Staging-spezifischen Journey-Konfigurationen. Es wird kein Modell veröffentlicht und es wird keine tatsächliche Änderung des Stadiums gezeigt.

In diesem Video enthalten:

* Öffnen Sie die Registerkarte **Stadien** im Arbeitsbereich Einkaufsgruppen und überprüfen Sie ein Live-Modell.
* Planen Sie den Lebenszyklus mit Marketing und Vertrieb und erstellen Sie dann einen Modellentwurf mit Phasennamen und Beschreibungen. Es wird nur ein Stufenmodell unterstützt.
* Bestimmen Sie eine oder mehrere Einstiegspunktstufen, eine Erfolgsstufe und optionale Fehlerstufen. Einstiegspunkte ermöglichen einer Gruppe den Eintritt aus einem leeren Status.
* Definieren Sie **Zulässige Transit-zu-**-Regeln für jede Nicht-Ziel-Phase. Transitionen können sich verzweigen, und eine Fehlerphase kann optional einen Reaktivierungspfad haben. Die Steuerelemente der Schrittlistenreihenfolge zeigen keine Progression an.
* Überprüfen Sie die Transitionstabelle, beheben Sie Validierungsfehler und bestätigen Sie die Veröffentlichung, um das Modell live zu schalten.
* Verknüpfen Sie das Live-Modell mit einer Interessenslösung. Wenn **Bestehende Einkaufsgruppen aktualisieren** aktiviert ist, werden bestehende Gruppen über den 24-stündigen Synchronisierungszyklus aktualisiert, nicht sofort.
* Konten mit **Hat Einkaufsgruppe** oder Personen mit **Mitglied der Einkaufsgruppe** weiterleiten, wobei das zugehörige Lösungsinteresse und eine **Einkaufsgruppeneinschränkung** verwendet werden.
* Verwenden Sie die Aktion **Einkaufsgruppenschritt aktualisieren**-Konto, um eine zulässige Transition anzufordern. Das verknüpfte Modell wendet keine Verschiebung an, die nicht zulässig ist.
* Verwenden Sie das **Konto-Ereignis für die Einkaufsgruppenphase**, um auf einen Fortschritt zu reagieren, mit **Einschränkungen für das neue Stadium**, das **vorherige Stadium** oder das **Aktivitätsdatum** nach Bedarf.
* Überprüfen Sie die resultierende Bedingung, Aktion oder Ereignisdefinition in den Knoteneigenschaften, bevor Sie die Journey verwenden.

>[!IMPORTANT]
>
>Gespeicherte Stadien können nicht entfernt werden und veröffentlichte Modelle sind schreibgeschützt. Überprüfen Sie vor der Veröffentlichung den Lebenszyklus und die zulässigen Transitionen. Verlassen Sie sich nicht als Wiederherstellungsstrategie auf das Löschen eines Modells. Bestätigen Sie die aktuellen Einschränkungen, bevor Sie irreversible Änderungen vornehmen.

In den Journey-Beispielen leitet eine Aufspaltungsbedingung für **Luma Secure** bei **Kauf** qualifizierte Konten oder kaufende Gruppenmitglieder weiter. Ihr Stadium ändert sich dadurch nicht. Wenn Sie nur das Lösungsinteresse auswählen, erfolgt keine Aufspaltung auf Stufenbasis.

Das Ereignisbeispiel gibt _Luma Secure_ und _Vorherige Phase: Awareness_ an, zeigt jedoch keine _Neue Phase_-Einschränkung an. Es ist nicht auf einen Übergang von der Bewusstseinsbildung zur Absicht beschränkt. Fügen Sie nur die Einschränkungen hinzu, die Ihr Szenario erfordert, und kopieren Sie kein abgelaufenes Demonstrationsdatum.

Weitere Informationen finden Sie unter [_Gruppen-Stadien kaufen_](https://experienceleague.adobe.com/de/docs/journey-optimizer-b2b/user/accounts/buying-groups/buying-group-stages) im Benutzerhandbuch.
