# Maltego Integration
## VirusTotal API v2.0 Endpoints
### Public API

All VirusTotal Public API v2 endpoints are supported that are applicable to Maltego Entities and includes the following:

1. [Retrieving file reports](https://www.virustotal.com/en/documentation/public-api/#getting-file-scans)

1. [Retrieving URL scan reports](https://www.virustotal.com/en/documentation/public-api/#getting-url-scans) with the parameters set as `?scan=1`

1. [Retrieving IP address reports](https://www.virustotal.com/en/documentation/public-api/#getting-ip-reports)

1. [Retrieving domain reports](https://www.virustotal.com/en/documentation/public-api/#getting-domain-reports)

### Private API

All VirusTotal Private API v2 endpoints are supported that are applicable to Maltego Entities and includes the following:

1. [Get the scan results for a file.](https://www.virustotal.com/en/documentation/private-api/#get-report)

1. [Get the scan results for a given URL](https://www.virustotal.com/en/documentation/private-api/#url-report) with the parameters set as `?scan=1&allinfo=1`

1. [Get information about a given IP address](https://www.virustotal.com/en/documentation/private-api/#ip-report)

1. [Get information about a given domain](https://www.virustotal.com/en/documentation/private-api/#domain-report)

## Maltego Configuration
### Maltego Configuration File
The Maltego Configuration File is available on GitHub as [`Maltego-Configuration-VirusTotal.mtz`](https://raw.githubusercontent.com/cmlh/Maltego-VirusTotal/master/Maltego-Configuration-VirusTotal.mtz).

### Maltego Transform Seed
The Maltego Transform Seed is hosted at [`https://cetas.paterva.com/TDS/runner/showseed/VirusTotal`](https://cetas.paterva.com/TDS/runner/showseed/VirusTotal).

### Maltego Transforms
#### Public API
All VirusTotal Public API v2.0 endpoints are supported that are applicable to Maltego Entities and include the following:

1. From "_Hash_" `maltego.Hash` To [`Retrieve File Report`](https://www.virustotal.com/en/documentation/public-api/#getting-file-scans)
1. From "_URL_" `maltego.URL` To [`Retrieve URL Report`](https://www.virustotal.com/en/documentation/public-api/#getting-url-scans)
1. From "_IPv4 Address_" `maltego.IPv4Address` To [`Retrieve IPv4 Address Report`](https://www.virustotal.com/en/documentation/public-api/#getting-ip-reports)
1. From "_Domain_" `maltego.Domain` To [`Retrieve Domain Report`](https://www.virustotal.com/en/documentation/public-api/#getting-domain-reports)

#### Private API
All VirusTotal Private API v2.0 endpoints are supported that are applicable to Maltego Entities and include the following:

1. From "_Hash_" `maltego.Hash` To [`Get File Report`](https://www.virustotal.com/en/documentation/private-api/#get-report)
1. From "_URL_" `maltego.URL` To [`Get URL Report`](https://www.virustotal.com/en/documentation/private-api/#url-report)
1. From "_IPv4 Address_" `maltego.IPv4Address` To [`Get IPv4 Address Report`](https://www.virustotal.com/en/documentation/private-api/#ip-report)
1. From "_Domain_" `maltego.Domain` To [`Get Domain Report`](https://www.virustotal.com/en/documentation/private-api/#domain-report)


## Maltego Entity
### Display Information
[`VirusTotal Permalink(s)`](https://www.virustotal.com/en/documentation/) are inserted into each "_URL_" `maltego.URL` and "_Hash_" `maltego.Hash` entity.

The URL from the `[scans][detail][value]` JSON field of both `URL Report` [Public](https://www.virustotal.com/en/documentation/public-api/#getting-url-scans) and [Private](https://www.virustotal.com/en/documentation/private-api/#url-report) VirusTotal API v2 endpoints is inserted into each "_Phrase_" `maltego.Phrase` entity.

### Bookmark
#### URL Report
The Bookmark of "_Phrase_" `maltego.Phrase` entity is `Green` if the `[scans][detail][detected]` value is `False` of either the `URL Report` [Public](https://www.virustotal.com/en/documentation/public-api/#getting-url-scans) and [Private](https://www.virustotal.com/en/documentation/private-api/#url-report) VirusTotal API v2 endpoints. 

The Bookmark of "_Phrase_" `maltego.Phrase` entity is `Red` if the `[scans][detail][detected]` value is `True` of either the `URL Report` [Public](https://www.virustotal.com/en/documentation/public-api/#getting-url-scans) and [Private](https://www.virustotal.com/en/documentation/private-api/#url-report) VirusTotal API v2 endpoints.

### Note
#### Domain Report

The Note of "_URL_" `maltego.URL` entity is the `[scandate]`, `[postive]` and `[total]` values of either the `URL Report` [Public](https://www.virustotal.com/en/documentation/public-api/#getting-domain-reports) and [Private](https://www.virustotal.com/en/documentation/private-api/#domain-report) VirusTotal API v2 endpoints.

The User Interface Message (UIMessage) is the `[scandate]`, `[postive]` and `[total]` values of either the `Domain Report` [Public](https://www.virustotal.com/en/documentation/public-api/#getting-domain-reports) and [Private](https://www.virustotal.com/en/documentation/private-api/#domain-report) VirusTotal API v2 endpoints to avoid duplication in the Note of each Maltego Entity.

### User Interface Message (UIMessage)
#### URL Report

The User Interface Message (UIMessage) is the `[scandate]`, `[postive]` and `[total]` values of either the `Domain Report` [Public](https://www.virustotal.com/en/documentation/public-api/#getting-domain-reports) and [Private](https://www.virustotal.com/en/documentation/private-api/#domain-report) VirusTotal API v2 endpoints.

