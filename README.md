<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=2563EB&center=true&vCenter=true&width=780&lines=DNS+Investigation+with+Splunk;Zeek+DNS+Telemetry;SPL+Threat+Hunting" alt="Animated project tagline" />
</p>

<h1 align="center">📊 DNS Log Analysis Using Splunk (Zeek Logs)</h1>

<p align="center">
  Hands-on SOC lab for ingesting, analyzing, and detecting DNS-based threats using Splunk Enterprise
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SIEM-Splunk-success" />
  <img src="https://img.shields.io/badge/Logs-Zeek-blue" />
  <img src="https://img.shields.io/badge/Language-SPL-orange" />
</p>

---

## Quick Navigation

- [Project Overview](#project-overview)
- [Learning Objectives](#learning-objectives)
- [Tools & Technologies](#tools-technologies)
- [Dataset Details](#dataset-details)
- [Lab Setup & Data Ingestion](#lab-setup-data-ingestion)
- [Analysis Tasks & SPL Queries](#analysis-tasks-spl-queries)
- [Key Findings](#key-findings)
- [Security Insights](#security-insights)
- [Dashboards & Alerts (Future Enhancements)](#dashboards-alerts-future-enhancements)
- [Conclusion](#conclusion)
- [Future Enhancements](#future-enhancements)
- [Beginner Notes (Quick Explanation)](#beginner-notes-quick-explanation)
- [Related SOC Projects](#related-soc-projects)
- [Credits & Learning References](#credits-learning-references)

## 📌 Project Overview

This project demonstrates how to **ingest, parse, and analyze DNS logs** using **Splunk Enterprise** in a SOC-style lab environment.  
Using **Zeek-style JSON DNS logs**, the project focuses on **DNS traffic visibility, behavioral analysis, and threat detection** using **Splunk Search Processing Language (SPL)**.

The lab helps simulate how SOC analysts investigate DNS telemetry to identify frequently queried domains, compare client query volumes, inspect query-type distribution and identify unusual patterns that need further validation.

For the screenshot-rich, step-by-step upload walkthrough, see [`guide.md`](guide.md).

---

## 🎯 Learning Objectives

By completing this project, you will gain hands-on experience with:

- Ingesting JSON-based DNS logs into Splunk
- Extracting and analyzing DNS metadata (domains, IPs, record types)
- Writing SPL queries for DNS traffic investigation
- Identifying suspicious DNS patterns and anomalies
- Building a strong foundation for DNS-based threat detection in SOC environments

---

## 🛠️ Tools & Technologies

- **Splunk Enterprise**
- **Zeek DNS Logs (JSON format)**
- **Splunk Search Processing Language (SPL)**

---

## 📂 Dataset Details

The dataset consists of **Zeek-style DNS logs** in JSON format with the following fields:

```

ts          → Event timestamp
id.orig_h  → Source (client) IP address
id.resp_h  → DNS server IP address
qtype      → DNS query type (A, AAAA, PTR, CNAME)
query      → Queried domain name
answers    → DNS response values
rcode      → DNS response code
rtt        → Round Trip Time

```

---

> **Verified dataset profile:** The committed `dns_logs.json` contains 1,200 records, 12 client IPs and 10 queried domains. The most frequent domains are `google.com` and `printer.local` (139 queries each). Query types are AAAA (321), A (313), PTR (309) and CNAME (257). Every record has `rcode=NOERROR`; the file contains no NXDOMAIN responses. Its timestamps span only about 18.3 milliseconds, so it supports field and volume exploration but not meaningful long-window beaconing or baseline analysis.

## ⚙️ Lab Setup & Data Ingestion

### Step 1: Upload DNS Logs

1. Open **Splunk Web**
2. Navigate to:
```

Settings → Add Data → Upload

```
3. Select the file:
```

dns_logs.json

````
4. Configure ingestion:
- **Source Type:** `json` (or custom `zeek:dns`)
- **Index:** Create a new index such as `dns_lab` (recommended)

---

### Step 2: Verify Data Ingestion

Confirm that logs are indexed successfully:

```spl
index=dns_lab | head 5
````

---

## 🔍 Analysis Tasks & SPL Queries

### 🔹 Task 1: Most Frequently Queried Domain Names

Identify domains queried most often in the environment.

```spl
index=dns_lab
| stats count by query
| sort -count
```

**SOC Use Case:**
Detect suspicious domains, malware beaconing, or potential C2 communication.

---

### 🔹 Task 2: Most Active Client IP Addresses

Identify hosts generating unusually high DNS traffic.

```spl
index=dns_lab
| stats count by id.orig_h
| sort -count
```

**SOC Use Case:**
Identify compromised endpoints or misconfigured systems.

---

### 🔹 Task 3: DNS Query Type Distribution

Analyze DNS record types to understand traffic patterns.

```spl
index=dns_lab
| stats count by qtype
| sort -count
```

**Common DNS Types:**

* `A` → IPv4 resolution
* `AAAA` → IPv6 resolution
* `CNAME` → Domain alias mapping
* `PTR` → Reverse DNS lookup

---

### 🔹 Task 4: DNS Response Codes and RTT

Check which response codes exist in the indexed data:

```spl
index=dns_lab
| stats count by rcode
| sort -count
```

Review response-time distribution by client:

```spl
index=dns_lab
| stats count avg(rtt) AS avg_rtt max(rtt) AS max_rtt by id.orig_h
| sort -num(avg_rtt)
```

The committed file contains only `NOERROR` responses. These searches document what is present; they do not validate NXDOMAIN alerting.

## 📈 Key Findings

* Ranked the 10 domains present in the sample; `google.com` and `printer.local` are tied at 139 queries each.
* Summarised DNS query volume across 12 client IPs; this sample does not define a production baseline for identifying high-volume hosts.
* Observed 321 AAAA, 313 A, 309 PTR and 257 CNAME queries.
* Reviewed RTT values (mean approximately 0.265 seconds; observed range approximately 0.010–0.500 seconds).
* Confirmed all 1,200 responses are `NOERROR`; failed lookups and NXDOMAIN behaviour are not represented.

---

## 🚨 Security Insights

These are useful follow-on detection use cases for a richer DNS dataset. **The committed sample does not independently demonstrate or validate these behaviours.**

* DNS tunnelling indicators, such as unusually long/high-entropy query labels and abnormal request volume.
* Periodic DNS activity that may warrant beaconing investigation.
* Excessive reverse lookups or unusual query-type patterns.
* NXDOMAIN spikes and other failed DNS responses (not present in this sample).
* Rare or newly observed domains, measured over a suitably long observation window.

---

## 📊 Dashboards & Alerts (Future Enhancements)

Planned improvements include:

* Interactive Splunk dashboards for DNS visibility
* Automated alerts for:

  * High DNS query volume
  * NXDOMAIN spikes
  * Rare or suspicious domains

---

## ✅ Conclusion

Through this project, I:

* Successfully ingested and analyzed DNS logs using Splunk
* Built SPL queries for DNS-focused investigations
* Identified security-relevant DNS patterns
* Gained practical SOC experience in SIEM-based log analysis

This project is well-suited for **SOC Analyst, SIEM Engineer, and Blue Team roles**.

---

## 🚀 Future Enhancements

* GeoIP enrichment for DNS responses
* DNS tunneling detection using entropy analysis
* Correlation with HTTP or proxy logs
* Automated alerting and reporting

---

⭐ *If you found this project useful, consider starring the repository!*

```

---

### Documentation note
The walkthrough and screenshots show the original lab steps. Validate the selected index, sourcetype and extracted field names in your own Splunk instance before reusing the searches.
```


---

## Beginner Notes (Quick Explanation)

This section explains the main terms used in this lab. You do not need to know them before starting.

- **DNS (Domain Name System):** The service that helps a device find the IP address for a domain name, such as `example.com`.
- **DNS query:** A question sent by a device asking for information about a domain.
- **DNS response:** The answer returned by the DNS server. It may contain an IP address or an error.
- **Zeek:** A network security monitoring tool that records network activity in structured logs. This lab uses Zeek-style DNS records.
- **JSON:** A text format that stores data as key-value pairs. Splunk can read JSON fields when the data is ingested correctly.
- **SIEM:** Security Information and Event Management. A platform that collects and searches security logs to help analysts identify suspicious activity.
- **Splunk:** The SIEM platform used in this lab to search and analyze the DNS events.
- **SPL:** Search Processing Language. It is the query language used in Splunk.
- **Index:** A place in Splunk where events are stored. Here, `dns_lab` is the example index name.
- **Source IP (`id.orig_h`):** The IP address of the device that started the DNS request.
- **DNS server IP (`id.resp_h`):** The IP address of the DNS server that received the request.
- **Query type (`qtype`):** The kind of DNS record requested. `A` usually requests an IPv4 address, `AAAA` an IPv6 address, `CNAME` an alias, and `PTR` a reverse lookup.
- **NXDOMAIN:** A DNS response meaning that the requested domain name does not exist.
- **RTT (Round-Trip Time):** The time taken for a request and response to travel between the client and server.
- **IOC (Indicator of Compromise):** An observable clue, such as a suspicious domain or IP address, that may be connected to malicious activity.
- **C2 (Command and Control):** Communication used by an attacker to send instructions to compromised systems or receive information from them.
- **DNS tunneling:** A technique that hides other data inside DNS queries or responses. Repeated or unusually large DNS requests can be a clue, but need investigation.
- **Beaconing:** Repeated communication at regular or similar time intervals. It can be a sign of malware checking in with a C2 server, but normal software can also create periodic traffic.
- **Baseline:** A picture of what normal activity looks like in an environment. Analysts compare current activity with this baseline to spot unusual changes.
- **False positive:** An alert that looks suspicious but is later found to be legitimate.
- **Threat hunting:** A proactive search through logs and telemetry for signs of suspicious activity that may not have triggered an alert.

### How to read a Splunk query

Example:

```spl
index=dns_lab
| stats count by query
| sort -count
```

- `index=dns_lab` searches events stored in the `dns_lab` index.
- `|` passes the search results to the next command. This is called a **pipe**.
- `stats count by query` counts how many events exist for each queried domain.
- `sort -count` sorts the result from the highest count to the lowest count.

### Beginner investigation approach

1. Confirm that events are arriving in Splunk and that the time range is correct.
2. Check which clients generate the most DNS requests.
3. Review the most frequently requested domains and look for unusual names or patterns.
4. Check response codes, query types, and timing for additional context.
5. Correlate suspicious DNS activity with endpoint, proxy, firewall, or authentication logs before deciding that a host is compromised.
6. Record the evidence, your reasoning, and what you would check next.

**Important:** A high query count, a rare domain or an NXDOMAIN response is not proof of compromise on its own. The committed sample contains no NXDOMAIN events. Validate the activity against a longer baseline and other evidence before escalating.

---

## Related SOC Projects

- [HTTP Log Analysis with Splunk](https://github.com/praharshkumar23/SSH-HTTP-Log-Analysis-using-Splunk) — extend investigation from DNS to HTTP request telemetry.
- [Web Traffic Dashboard](https://github.com/praharshkumar23/Splunk-Dashboard-for-Web-Traffic-Logs) — review Apache access patterns and response codes.
- [Multi-Source Log Correlation Lab](https://github.com/praharshkumar23/SOC-Multi-Source-Log-Correlation-Lab) — practise correlating DNS-adjacent network evidence with authentication, firewall and application logs.
- [SOC Analyst Playbooks](https://github.com/praharshkumar23/soc-analyst-playbooks) — use the investigation workflow and triage templates alongside this lab.

## Credits & Learning References

This repository is maintained as a personal learning lab by **Praharsh Kumar**. The explanations and beginner notes in this README are written to make the workflow easier to follow. Where external datasets, tools, or ideas are used, their original owners and licenses should be credited in the relevant files. Tool documentation: [Splunk Search Reference](https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference) · [Zeek DNS Log Reference](https://docs.zeek.org/en/current/reference/logs/dns.html) · [MITRE ATT&CK](https://attack.mitre.org/).

[GitHub](https://github.com/praharshkumar23) · [LinkedIn](https://www.linkedin.com/in/praharshkumar23)
