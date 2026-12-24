# Security Policy / Sicherheitsrichtlinie

> **Response times:** This is a small open-source project. All response times named in this repository are goals, not commitments.
>
> **Antwortzeiten:** Dies ist ein kleines Open-Source-Projekt. Alle in diesem Repository genannten Antwortzeiten sind Ziele, keine Zusagen.

[English](#english) | [Deutsch](#deutsch)

---

<a name="english"></a>
## English

### Reporting a vulnerability

Please report security issues privately through GitHub [Private Vulnerability Reporting](https://github.com/open201miles/open-compute-mcp/security/advisories/new).

- **Fallback if the link above shows no reporting form** (private reporting is not enabled for this repository): open a [detail-free security contact request](https://github.com/open201miles/open-compute-mcp/issues/new?title=Security%20contact%20request) that contains only the words "Security contact request" - no vulnerability details, logs, paths or data. A maintainer will then arrange a private channel.
- There is currently no monitored security mailbox; please do not report by e-mail and never put vulnerability details into a public issue.

Maintainers aim to acknowledge reports within 48 hours, provide an initial triage within 5 business days, and deliver a fix or mitigation within 30 calendar days for confirmed vulnerabilities before public disclosure. These are maintainer response targets; they are not runtime guarantees or a certification.

### Supported versions

| Version | Support |
|---|---|
| 0.1.x | Active preview line |
| Earlier versions | No longer maintained |

### Scope and operational notes

`open-compute-mcp` is a Node.js launcher for the separate Python [open-compute](https://github.com/open201miles/open-compute) server. It forwards the MCP stdio streams to a child process. This transport does not filter network access.

- Installing the npm package contacts npm. The default `uvx` launch fetches the Python project from GitHub, and the optional interactive update notice can check npm. The Python child and the MCP client may make their own network requests.
- The child inherits the launching process's environment and operating-system privileges. This package does not provide a sandbox, firewall, environment scrubber, or privilege drop.
- Action modes, deny lists, input targeting, and signal behavior belong to the Python server. Review its documentation and configure the MCP client's own tool approval controls. This launcher does not enforce those controls.
- Real screen capture and input require an interactive Windows desktop on the MCP client's host. Tool results, including screenshots, are returned through the MCP client; the client controls their downstream routing and storage.
- The Node.js wrapper tests do not certify live desktop behavior, provider behavior, or network isolation.

Treat screen content and other external input as untrusted. Review permissions and network access for the complete process tree and the MCP client you choose to run.

---

<a name="deutsch"></a>
## Deutsch

### Sicherheitslücke melden

Bitte melde Sicherheitsprobleme vertraulich über GitHub [Private Vulnerability Reporting](https://github.com/open201miles/open-compute-mcp/security/advisories/new).

- **Ausweichweg, falls der Link oben kein Meldeformular zeigt** (private Meldungen sind für dieses Repository nicht aktiviert): eine [detailfreie Sicherheitskontakt-Anfrage](https://github.com/open201miles/open-compute-mcp/issues/new?title=Security%20contact%20request) eröffnen, die nur die Worte „Security contact request“ enthält - keine Schwachstellendetails, Logs, Pfade oder Daten. Ein Maintainer vereinbart dann einen vertraulichen Kanal.
- Derzeit gibt es kein überwachtes Postfach für Sicherheitsmeldungen; bitte nicht per E-Mail melden und niemals Schwachstellendetails in ein öffentliches Issue schreiben.

Die Maintainer bemühen sich, Meldungen innerhalb von 48 Stunden zu bestätigen, innerhalb von 5 Werktagen eine erste Triage vorzunehmen und bei bestätigten Sicherheitslücken vor einer öffentlichen Bekanntgabe innerhalb von 30 Kalendertagen eine Korrektur oder Schutzmaßnahme bereitzustellen. Das sind Reaktionsziele der Maintainer, keine Laufzeitgarantie oder Zertifizierung.

### Unterstützte Versionen

| Version | Unterstützung |
|---|---|
| 0.1.x | Aktive Vorabversionsreihe |
| Ältere Versionen | Werden nicht mehr gepflegt |

### Umfang und Betriebshinweise

`open-compute-mcp` ist ein Node.js-Launcher für den separaten Python-Server [open-compute](https://github.com/open201miles/open-compute). Er leitet die MCP-stdio-Datenströme an einen Kindprozess weiter. Dieser Transport filtert keinen Netzwerkzugriff.

- Die npm-Installation kontaktiert npm. Der Standardstart mit `uvx` lädt das Python-Projekt von GitHub; der optionale Update-Hinweis im interaktiven Terminal kann npm abfragen. Der Python-Kindprozess und der MCP-Client können eigene Netzwerkanfragen stellen.
- Der Kindprozess erbt Umgebung und Betriebssystemrechte des startenden Prozesses. Dieses Paket stellt weder Sandbox noch Firewall, Umgebungsbereinigung oder Rechteabbau bereit.
- Aktionsmodi, Sperrlisten, Eingabezielauswahl und Signalverhalten gehören zum Python-Server. Prüfe dessen Dokumentation und richte die eigenen Werkzeugfreigaben des MCP-Clients ein. Dieser Launcher erzwingt diese Freigaben nicht.
- Echte Bildschirmaufnahme und Eingaben erfordern einen interaktiven Windows-Desktop auf dem Host des MCP-Clients. Werkzeugergebnisse einschließlich Screenshots werden über den MCP-Client zurückgegeben; der Client steuert deren weitere Weiterleitung und Speicherung.
- Die Tests des Node.js-Wrappers zertifizieren weder Live-Desktop-Verhalten noch Providerverhalten oder Netzwerktrennung.

Behandle Bildschirminhalte und andere externe Eingaben als nicht vertrauenswürdig. Prüfe Berechtigungen und Netzwerkzugriff für den gesamten Prozessbaum und den gewählten MCP-Client.
