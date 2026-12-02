# Virtualisierte Standortumgebung

Dokumentation einer virtualisierten und segmentierten IT-Standortumgebung auf Basis von Microsoft Hyper-V, Debian 13 und Windows Server 2025.

Das Projekt umfasst den Aufbau der virtuellen Infrastruktur, die Implementierung einer VLAN-basierten Netzwerkarchitektur, die zentrale Identitäts- und Berechtigungsverwaltung sowie die Absicherung und technische Überprüfung der Umgebung.

## Projektübersicht

Ziel des Projekts ist die Bereitstellung einer strukturierten Standortumgebung mit getrennten Client-, Server- und Managementnetzen.

Die Kommunikation zwischen den Netzwerksegmenten wird über einen Debian-basierten Router gesteuert. Administrative Zugriffe erfolgen über ein dediziertes Managementsystem. Ergänzend wurden Sicherheitsmaßnahmen, Protokollierung, Patchmanagement sowie Backup- und Wiederherstellungsverfahren umgesetzt und überprüft.

## Architektur

### Infrastruktur

Die Virtualisierung erfolgt über Microsoft Hyper-V.

| Komponente | Konfiguration |
|---|---|
| Hypervisor | Microsoft Hyper-V |
| Router | Debian 13 |
| Domain Controller | Windows Server 2025 |
| File Server | Windows Server 2025 |
| Client | Windows 11 Pro |
| Administration | Windows-Administrationssystem |

### Virtuelle Systeme

| System | Betriebssystem | Funktion | IP-Adresse |
|---|---|---|---|
| `RTR01` | Debian 13 | Routing, VLANs, NAT und Firewall | `10.77.0.2/29` |
| `DC01` | Windows Server 2025 | Active Directory und DNS | `10.77.20.10/24` |
| `FS01` | Windows Server 2025 | SMB-Dateidienste | `10.77.20.20/24` |
| `CL01` | Windows 11 Pro | Domänenclient | `10.77.10.11/23` |
| `ADM01` | Windows | Zentrale Administration | `10.77.30.10/24` |

### Netzwerksegmentierung

Die interne Netzwerkarchitektur basiert auf VLANs und getrennten IPv4-Subnetzen.

| VLAN | Netzwerk | Gateway | Verwendung |
|---|---|---|---|
| 10 | `10.77.10.0/23` | `10.77.10.1` | Clientnetz |
| 20 | `10.77.20.0/24` | `10.77.20.1` | Servernetz |
| 30 | `10.77.30.0/24` | `10.77.30.1` | Managementnetz |
| 99 | – | – | Native-/Parking-VLAN |

`RTR01` übernimmt das Inter-VLAN-Routing, IPv4-Forwarding, NAT und die zentrale Paketfilterung über `nftables`.

## Technische Implementierung

### Virtualisierung und Netzwerk

1. Bereitstellung virtueller Maschinen unter Hyper-V.
2. Konfiguration interner und privater virtueller Switches.
3. Implementierung der VLAN-Segmentierung nach IEEE 802.1Q.
4. Einrichtung statischer IPv4-Konfigurationen.
5. Konfiguration von Routing und NAT.
6. Überprüfung der Netzwerkkommunikation zwischen den Segmenten.

### Active Directory und Identitätsverwaltung

1. Einrichtung einer Active-Directory-Domäne.
2. Verwaltung von Benutzerkonten, Gruppen und Organisationseinheiten.
3. Implementierung und Überprüfung von Gruppenrichtlinien (GPO).
4. Verwaltung privilegierter Konten und Dienstkonten.
5. Konfiguration und Überprüfung von Windows LAPS.

### Fileserver und Berechtigungen

1. Einrichtung von SMB-Freigaben.
2. Strukturierung der Datenbereiche nach organisatorischen Zuständigkeiten.
3. Umsetzung rollenbasierter Berechtigungen über Active-Directory-Gruppen.
4. Konfiguration von NTFS Access Control Lists (ACLs).
5. Überprüfung erlaubter und verweigerter Zugriffe.
6. Einrichtung einer eingeschränkten geplanten Aufgabe für die Dateiauswertung.

### Systemhärtung und Zugriffsschutz

1. Analyse bestehender Sicherheitskonfigurationen.
2. Identifikation privilegierter Konten und fehlerhafter Berechtigungsstrukturen.
3. Härtung der Windows-Systeme.
4. Deaktivierung des direkten SSH-Root-Zugangs auf dem Debian-Router.
5. Einschränkung administrativer Anmeldemöglichkeiten.
6. Überprüfung der effektiven Sicherheitskonfigurationen.

### Firewall und Netzwerkzugriff

1. Implementierung eines restriktiven Firewall-Regelwerks mit `nftables`.
2. Steuerung der Kommunikation zwischen den VLANs.
3. Trennung administrativer Zugriffe vom Clientnetz.
4. Zentralisierung der Administration über `ADM01`.
5. Prüfung erlaubter und blockierter Netzwerkverbindungen.

### Betrieb und Wiederherstellung

1. Auswertung von Windows Security Events und SSH-Logs.
2. Kontrollierte Paketaktualisierung unter Debian.
3. Durchführung von Datei- und Konfigurationssicherungen.
4. Integritätsprüfung anhand von SHA-256-Prüfsummen.
5. Durchführung von Restore-Tests.
6. Kontrollierte Wiederherstellung des SMB-Dateidienstes.
7. Überprüfung der definierten RTO- und RPO-Ziele.

## Administrationsarchitektur

Administrative Verbindungen werden über das dedizierte Managementnetz geführt.

```text
ADM01
10.77.30.10
    |
    +---- SSH ------> RTR01
    |
    +---- RSAT -----> DC01
    |
    +---- WinRM ----> FS01
    |
    +---- RDP ------> FS01
```

Direkte administrative Zugriffe aus dem Clientnetz sind durch das Firewall-Regelwerk eingeschränkt.

Der unabhängige Recovery-Zugang erfolgt über Hyper-V VMConnect.

## Sicherheits- und Funktionsprüfungen

Die technische Umsetzung wurde anhand definierter Prüfverfahren validiert.

| Prüfbereich | Validierung |
|---|---|
| Netzwerk | Routing und VLAN-Kommunikation |
| Active Directory | Benutzer-, Gruppen- und GPO-Verwaltung |
| LAPS | Verschlüsselte Kennwortsicherung |
| Fileserver | SMB- und NTFS-Berechtigungen |
| Systemhärtung | SSH- und Windows-Sicherheitseinstellungen |
| Firewall | Erlaubte und blockierte Verbindungen |
| Logging | Windows- und SSH-Anmeldeereignisse |
| Backup | SHA-256-Integritätsvergleich |
| Restore | Wiederherstellung von Dateien und Konfigurationen |
| Recovery | Kontrollierte Wiederherstellung des Dateidienstes |

Das technische Abschlussaudit umfasste fünf definierte Stichproben. Alle fünf Prüfungen erfüllten den dokumentierten Soll-Zustand.

## Dokumentation

Die detaillierte technische Projektdokumentation befindet sich im Verzeichnis `docs/`.

Sie umfasst unter anderem:

1. Bereitstellung der virtuellen Infrastruktur
2. Installation und Grundkonfiguration der Systeme
3. Technische Legacy-Baseline
4. Sicherheitsanalyse und Maßnahmenplanung
5. Systemhärtung und Wirksamkeitsprüfung
6. Netzwerkregelwerk und Firewall-Prüfungen
7. Betriebsüberwachung und Patchmanagement
8. Backup, Restore und Service-Recovery
9. Technisches Abschlussaudit
10. Projektabschluss und Betriebsübergabe

Technische Screenshots und weitere Nachweise befinden sich im Verzeichnis `images/`.

## Voraussetzungen

Für die Reproduktion der Umgebung werden folgende Komponenten benötigt:

1. Windows-Host mit aktivierter Hyper-V-Rolle
2. Ausreichende CPU-, RAM- und Speicherressourcen
3. Debian-13-Installationsmedium
4. Windows Server 2025-Installationsmedium
5. Windows-11-Pro-Installationsmedium
6. Kenntnisse in IPv4, VLAN, Routing und Firewall-Konfiguration
7. Grundkenntnisse in Active Directory, PowerShell und Linux-Systemadministration

Die konkreten Konfigurationsparameter und Umsetzungsschritte sind in den jeweiligen Dokumentationsdateien beschrieben.

## Sicherheitshinweise

1. Zugangsdaten, Kennwörter und private Schlüssel dürfen nicht im Repository gespeichert werden.
2. Administrative Zugriffe sind auf die erforderlichen Managementpfade zu beschränken.
3. Änderungen an Firewall- und Routing-Konfigurationen müssen mit einem Wiederherstellungsweg abgesichert werden.
4. Hyper-V-Checkpoints ersetzen keine unabhängigen Datensicherungen.
5. Sicherheitsupdates und Systemprotokolle müssen regelmäßig überprüft werden.
6. Die dokumentierte Umgebung ist als isoliertes Laborszenario ausgelegt und nicht ohne zusätzliche Prüfung für einen produktiven Einsatz vorgesehen.

## Projektstatus

Die technische Umsetzung und die dokumentierten Abschlussprüfungen sind abgeschlossen.

Der Projektstand umfasst:

1. Eine segmentierte virtuelle Standortinfrastruktur.
2. Zentrale Identitäts- und Berechtigungsverwaltung.
3. Einen dedizierten administrativen Zugangsweg.
4. Umgesetzte und überprüfte Sicherheitsmaßnahmen.
5. Dokumentierte Backup-, Restore- und Recovery-Verfahren.
6. Technische Nachweise und vorbereitete Betriebsübergabe.

Der finale Hyper-V-Sicherungsstand ist unter `Finaler-Projektstand` dokumentiert.
