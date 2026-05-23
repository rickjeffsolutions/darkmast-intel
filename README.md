# DarkMast Intelligence
> When a 300-ton trawler kills its transponder inside an EEZ, that's not a technical glitch — that's your claim denied

DarkMast Intelligence ingests live and historical AIS feed data to flag vessels that go dark inside exclusive economic zones, cross-referencing blackout events against known IUU fishing corridors, storm data, and open P&I insurance claims. Marine underwriters and P&I clubs use it to build a vessel's full behavioral risk profile before a single dollar of coverage is written. I built the prototype in a weekend after reading about a $4M trawler claim that screamed fraud and nobody caught it.

## Features
- Real-time AIS dark event detection with configurable EEZ boundary overlays
- Correlates transponder blackouts against 14,000+ catalogued IUU fishing corridors across 6 ocean basins
- Automated risk scoring pipeline integrates directly with Lloyd's open claims registry
- Full vessel behavioral timeline — every port call, every anomaly, every gap. Going back years.
- P&I club alert webhooks with per-underwriter routing rules

## Supported Integrations
exactEarth AIS, Spire Maritime, Lloyd's List Intelligence, MarineTraffic, VesselWatch Pro, OceanGuard API, Salesforce Financial Services Cloud, ClaimsBridge, S&P Global Market Intelligence, PortSentry Network, DataMarine Exchange, Windward

## Architecture
DarkMast runs as a set of loosely coupled microservices — an ingestion layer, a correlation engine, a risk scoring service, and a notification dispatcher — all communicating over a Kafka event bus. AIS stream data lands in MongoDB first for raw event storage, then flows into a Redis cluster that handles the long-term behavioral timeline and vessel history going back to 2015. The correlation engine runs continuously, pulling blackout windows against a PostGIS spatial index of every EEZ boundary on the planet. Nothing is batched. Everything is live.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.