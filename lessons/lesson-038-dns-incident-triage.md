# Lesson 038 — DNS incident triage: records, resolver path and cache

**Domain:** Networking / DNS / cross-platform troubleshooting  
**Duration:** 30 minutes  
**Assumptions:** Windows 10/11 with PowerShell 5.1+ and the DnsClient module; Linux with `dig` (BIND utilities). Optional Linux cache inspection uses systemd-resolved. Queries target public test domains and public recursive resolvers; no scanning or configuration changes.

## Objective

Separate four common failure layers: record data, recursive resolver behaviour, client-side resolution and application connectivity. Practise record-type queries, compare the configured resolver with an explicitly selected resolver, and capture evidence without flushing caches or changing DNS settings.

## For Dummies 🧸

DNS (Domain Name System) is the directory that maps names such as `example.com` to records such as IP addresses.

A **stub resolver** is the client-side component that asks a recursive DNS resolver for answers. The recursive resolver finds or caches answers. An **authoritative server** publishes the original DNS data for a zone.

A successful DNS lookup proves name resolution worked for that query. It does not prove that TCP, TLS or the application is healthy.

## 30-minute plan

| Time | Activity |
|---|---|
| 0–5 min | Identify configured DNS servers and resolver path |
| 5–12 min | Query A, AAAA, CNAME, MX and TXT records |
| 12–20 min | Compare configured and alternate recursive resolvers |
| 20–26 min | Inspect cache and classify failure evidence |
| 26–30 min | Write a short incident finding and self-check |

## 1. Identify the configured resolver — 5 minutes

### Windows PowerShell

```powershell
Get-DnsClientServerAddress |
  Where-Object { $_.ServerAddresses.Count -gt 0 } |
  Format-Table InterfaceAlias, AddressFamily, ServerAddresses -AutoSize

Get-DnsClientGlobalSetting
```

### Linux

```bash
cat /etc/resolv.conf
ip route
```

If systemd-resolved is in use:

```bash
resolvectl status
```

**Interpretation:** `/etc/resolv.conf` may point to a local stub such as `127.0.0.53`; that is not necessarily the upstream DNS server. Use `resolvectl status` to inspect per-link DNS servers and routing domains when systemd-resolved manages resolution.

## 2. Inspect record types — 7 minutes

Use `example.com` as a stable public test name. Public DNS data can change; do not hard-code expected IP addresses.

### Windows PowerShell

```powershell
$domain = 'example.com'

'A','AAAA','NS','SOA','MX','TXT' | ForEach-Object {
    "`n--- $_ ---"
    Resolve-DnsName -Name $domain -Type $_ -DnsOnly -ErrorAction Continue
}
```

To inspect a CNAME, query a known alias such as `www.microsoft.com`:

```powershell
Resolve-DnsName -Name www.microsoft.com -Type CNAME -DnsOnly
```

### Linux

```bash
for type in A AAAA NS SOA MX TXT; do
  echo "--- $type ---"
  dig example.com "$type" +noall +answer
done

dig www.microsoft.com CNAME +noall +answer
```

**Record reminders:**

- A: IPv4 address.
- AAAA: IPv6 address.
- CNAME: alias to another DNS name.
- MX: mail exchangers and their priorities.
- NS: authoritative name servers for a zone.
- SOA: zone authority metadata, including serial and timers.
- TXT: arbitrary text records, often used for domain verification and email security.

The TTL (time to live) in an answer is the remaining cache lifetime reported by that responding resolver, not necessarily the original configured TTL.

## 3. Compare recursive resolvers — 8 minutes

Compare the configured resolver with Cloudflare's public resolver at `1.1.1.1`. This is a diagnostic comparison only; it does not change your machine's DNS settings.

### Windows PowerShell

```powershell
Resolve-DnsName example.com -Type A -DnsOnly
Resolve-DnsName example.com -Type A -Server 1.1.1.1 -DnsOnly
```

### Linux

```bash
dig example.com A
dig @1.1.1.1 example.com A
```

Compare:

- Did both resolvers return an answer?
- Are the returned records consistent? CDN and geo-aware DNS can legitimately return different addresses.
- What TTL did each return?
- Did one time out, refuse the query or return SERVFAIL?

Do not conclude that a resolver is faulty solely because two answers differ. DNS load balancing, geo-routing, cache age and split-horizon DNS (different answers for internal and external clients) can all explain differences.

## 4. Inspect cache and classify evidence — 6 minutes

### Windows PowerShell

```powershell
Resolve-DnsName example.com -Type A -CacheOnly -ErrorAction Continue
Get-DnsClientCache |
  Where-Object { $_.Entry -match 'example.com' } |
  Format-Table Entry, RecordName, RecordType, TimeToLive, Data -AutoSize
```

### Linux

If systemd-resolved is active:

```bash
resolvectl statistics
resolvectl status
```

For a local resolver that supports cache inspection, use its own documented administrative interface. `dig` queries a DNS server; it does not provide a portable way to dump that server's cache.

**Failure classification:**

| Observation | Possible interpretation |
|---|---|
| NXDOMAIN | Resolver says the queried name does not exist |
| NOERROR with no requested records | Name may exist, but requested record type may not |
| SERVFAIL | Resolver could not complete processing; investigate upstream, DNSSEC validation and authoritative reachability |
| REFUSED | Server policy declined the query |
| Timeout | No usable response; investigate routing, firewall, server health and UDP/TCP 53 reachability |
| Different internal/external answers | May be intentional split-horizon DNS |

A DNS timeout is not proof that UDP/53 alone is blocked: DNS can retry over TCP, and large responses or truncation may require TCP.

## 5. Exercise and self-check — 4 minutes

Run the record queries and resolver comparison on your own Windows or Linux machine.

Create a short incident note with:

1. Configured DNS server(s) or local resolver.
2. A and AAAA query outcome.
3. One additional record type and its purpose.
4. Whether the configured and alternate resolver agree.
5. One plausible explanation for any difference.

**Expected outcome:** a small evidence-based DNS report that distinguishes record data, resolver behaviour and local cache evidence. Do not flush caches or alter resolver configuration.

## Production and interview relevance

This workflow prevents a common operational mistake: treating every connection failure as a DNS outage. In production, preserve the failing hostname, timestamp, client subnet, resolver identity, query type and response code. Then correlate DNS with TCP connectivity, TLS validation and application health. For split-horizon environments, compare only against approved internal and external resolvers.

## Key operational pitfalls

- Do not publish internal hostnames, private DNS zones, resolver IPs or search suffixes in public incident notes.
- A public resolver is not a valid substitute for an organisation's internal resolver when testing private zones.
- Avoid `ipconfig /flushdns`, restarting resolver services or editing `resolv.conf` as first-response steps; preserve evidence before remediation.
- Windows `Resolve-DnsName` and Linux `dig` are not identical: the former uses Windows DNS client behaviour and supports cache-only queries; the latter sends explicit DNS queries to a selected server.

## Completion checkpoint

Report the OS, configured resolver type (you may redact its address), whether A/AAAA succeeded, whether the two resolvers agreed, and one likely explanation for any discrepancy. Do not paste internal DNS records or private network details.
