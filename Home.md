# Maltego Transform
## Supported VirusTotal Public API v2.0 Endpoints
All VirusTotal Pubilc API v2 endpoints are supported that are applicable to Maltego Entities and includes the following:

1. [Retrieving URL scan reports](https://www.virustotal.com/en/documentation/public-api/#getting-url-scans)

1. [Retrieving IP address reports](https://www.virustotal.com/en/documentation/public-api/#getting-ip-reports)

1. [Retrieving domain reports](https://www.virustotal.com/en/documentation/public-api/#getting-domain-reports).

## Maltego Configuration File
The Maltego Configuration File is available on GitHub as [`Maltego-Configuration-VirusTotal.mtz`](https://raw.githubusercontent.com/cmlh/Maltego-VirusTotal/master/Maltego-Configuration-VirusTotal.mtz).

### Maltego Transform Seed
The Maltego Transform Seed is hosted at [`https://cetas.paterva.com/TDS/runner/showseed/VirusTotal`](https://cetas.paterva.com/TDS/runner/showseed/VirusTotal).

### Maltego Transforms
All VirusTotal Public API v2.0 endpoints are supported that are applicable to Maltego Entities and include the following:

1. From "_URL_" `maltego.URL` To [`VirusTotal Public API v2.0`](https://www.virustotal.com/en/documentation/public-api/#getting-url-scans)
1. From "_IPv4 Address_" `maltego.IPv4Address` To [`VirusTotal Public API v2.0`](https://www.virustotal.com/en/documentation/public-api/#getting-ip-reports)
1. From "_Domain_" `maltego.Domain` To [`VirusTotal Public API v2.0`](https://www.virustotal.com/en/documentation/public-api/#getting-ip-reports)

#### Maltego Entity Display Information
[`VirusTotal Permalink(s)`](https://www.virustotal.com/en/documentation/public-api/) are inserted into each "_URL_" entity.