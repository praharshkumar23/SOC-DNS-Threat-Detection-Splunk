# DNS Threat Detection and Analysis with Splunk

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=2563EB&center=true&vCenter=true&width=760&lines=DNS+Telemetry+Analysis;SPL+Investigation+Queries;SOC+Detection+Practice" alt="Animated project tagline" />
</p>

<p align="center">
  <img alt="Splunk" src="https://img.shields.io/badge/SIEM-Splunk-000000?logo=splunk" />
  <img alt="Data" src="https://img.shields.io/badge/Data-Zeek--style%20DNS-blue" />
  <img alt="Records" src="https://img.shields.io/badge/Sample-1%2C200%20events-2F855A" />
</p>

A focused SOC lab for ingesting Zeek-style DNS telemetry, exploring client and domain activity, and writing Splunk Search Processing Language (SPL) queries.

This repository contains a newline-delimited JSON sample dataset and an extended walkthrough with ingestion screenshots and investigation examples.

## Project contents

| File | Purpose |
|---|---|
| [dns_logs.json](dns_logs.json) | DNS sample data (NDJSON: one JSON object per line) |
| [guide.md](guide.md) | Expanded walkthrough with setup and Splunk screenshots |
| [README.md](README.md) | Project overview, dataset profile and starter searches |

## Dataset profile

The committed dataset was inspected directly.

| Measure | Observed value |
|---|---:|
| Records | 1,200 |
| Unique client IPs | 12 |
| Unique queried domains | 10 |
| DNS response codes | 1 — `NOERROR` |
| A queries | 313 |
| AAAA queries | 321 |
| PTR queries | 309 |
| CNAME queries | 257 |

**Important limitation:** every record in the included sample has `rcode=NOERROR`. The current dataset therefore does not demonstrate NXDOMAIN spikes or failed DNS lookups. It is useful for query-volume analysis, client/domain baselining and record-type exploration; add a separate, clearly labelled dataset before claiming NXDOMAIN or DNS-tunnelling detection.

## Lab setup

1. Open Splunk Web and select **Settings → Add Data → Upload**.
2. Upload `dns_logs.json`.
3. Set the source type to JSON (or a custom Zeek DNS sourcetype if you have configured one).
4. Select or create the index `dns_lab`.
5. Search the index and verify that the expected fields are extracted.

Verification search:

```spl
index=dns_lab sourcetype=_json
| head 10
```

The exact sourcetype depends on your ingestion configuration. Adjust it if you use a custom sourcetype.

## Investigation queries

### 1. Most frequently queried domains

```spl
index=dns_lab
| stats count AS query_count by query
| sort - query_count
| head 10
```

Use this to establish which domains dominate the sample. A high query count is not, by itself, malicious.

### 2. Most active DNS clients

```spl
index=dns_lab
| stats count AS query_count by id.orig_h
| sort - query_count
| head 10
```

Review unusually active clients and compare them with their expected role and baseline.

### 3. Query-type and response-code distribution

```spl
index=dns_lab
| stats count by qtype rcode
| sort - count
```

This sample contains A, AAAA, PTR and CNAME queries, all with `NOERROR` responses.

### 4. DNS response-time review

```spl
index=dns_lab
| stats avg(rtt) AS avg_rtt max(rtt) AS max_rtt by id.orig_h
| sort - avg_rtt
```

Use response time as context, not as a standalone threat indicator.

## Analyst workflow

1. Confirm the selected time range and that DNS events are arriving.
2. Check the parsed fields and compare timestamps with the source timezone.
3. Review client volume, queried domains, query types and response codes.
4. Pivot on unusual clients or domains and correlate with endpoint, proxy, firewall or authentication telemetry.
5. Record what the evidence supports, what remains uncertain and what should be checked next.

An unusual domain, high query count or response-time outlier is an investigation lead, not proof of compromise.

## Scope and limitations

- The repository contains a sample dataset, not a live DNS sensor feed.
- The data is Zeek-style structured DNS telemetry; this repository does not include a Zeek deployment or packet-capture pipeline.
- The included data has no NXDOMAIN responses, so NXDOMAIN detection cannot be validated from this sample.
- DNS tunnelling and beaconing require additional indicators and context. Repeated requests alone are insufficient.
- No live alerting or production monitoring configuration is included.

## References

- [Splunk Search Reference](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/WhatsInThisManual)
- [Zeek DNS Log Reference](https://docs.zeek.org/en/current/reference/logs/dns.html)
- [MITRE ATT&CK](https://attack.mitre.org/)

Maintained by [Praharsh Kumar](https://github.com/praharshkumar23) as a SOC learning project. The goal is to practise evidence-led DNS analysis, not to overstate sample findings.
