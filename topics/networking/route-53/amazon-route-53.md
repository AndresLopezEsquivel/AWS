# Amazon Route 53

## DNS basics

### What is DNS?

- DNS, the Domain Name System, is a worldwide network of servers that translates domain names into IP addresses [[1]].
- A domain name is a readable name, such as `example.com`, that a user types in a browser to open a website [[1]].
- An IP address is a number that identifies a device on the internet, such as `192.0.2.44` for a web server [[1]].
- IP addresses come in two formats: IPv4, such as `192.0.2.44`, and IPv6, such as `2001:db8:85a3::abcd:1:2345` [[1]].
- Computers find each other by IP address, so a browser needs a website's IP address before it can contact it [[1]].
- DNS works much like a phone book: you look up a name (the domain name), and DNS gives you the number that goes with it (the IP address) [[3]].
- A DNS query is a request sent to DNS, usually to ask for the IP address behind a domain name [[1]].
- With DNS, a website can move to a new IP address while its users keep typing the same domain name.

### What are the parts of a domain name?

![The domain name www.example.com split into its subdomain, registered domain, top-level domain and root](img/dns-domain-name-parts.svg)

*Fig. 1. The parts of the domain name `www.example.com`.*

- A domain name is a series of labels separated by dots: `www.example.com` has three labels (Fig. 1) [[4]].
- The labels of a domain name go from specific to general, so DNS works through them from right to left.
- The root is the starting point of every domain name, written as a final dot that is usually left out (Fig. 1).
- With the root included, `www.example.com` is written `www.example.com.`, and DNS treats both as the same name.
- The top-level domain (TLD) is the last part of a domain name, such as `.com`, `.org` or `.ninja` (Fig. 1) [[1]].
- A TLD is either generic, such as `.bike`, or geographic, which means it's associated with a country or city [[1]].
- The registered domain, such as `example.com`, is the name a domain owner registers to put a website on the internet (Fig. 1) [[1]].
- A subdomain adds one or more labels in front of the registered domain, such as `www.example.com` (Fig. 1) [[1]].
- Each label can be up to 63 bytes long, and a whole domain name up to 255 bytes, including the dots [[4]].

### How does a domain name become an IP address?

![A DNS resolver asks the root, .com and example.com name servers in turn, then returns the IP address to the browser](img/dns-resolution.svg)

*Fig. 2. How a browser gets the IP address of `www.example.com` and then requests the web page.*

- DNS has two main kinds of servers: resolvers, which look up answers, and authoritative name servers, which hold them [[1]].
- A DNS resolver is a server that looks up domain names for a user's device, often run by the user's internet provider [[1]].
- An authoritative name server holds the definitive information about one part of DNS, such as `.com` [[1]].
- Step 1: The browser asks the DNS resolver for the IP address of `www.example.com` (Fig. 2) [[2]].
- Step 2: The resolver asks a root name server, which tells it where to find the `.com` name servers (Fig. 2) [[2]].
- Step 3: The resolver asks a `.com` name server, which replies with the name servers for `example.com` (Fig. 2) [[2]].
- Step 4: The resolver asks an `example.com` name server, which replies with the IP address, `192.0.2.44` (Fig. 2) [[2]].
- Step 5: The resolver returns the IP address to the browser, which has been waiting for this one answer (Fig. 2) [[2]].
- Step 6: The browser sends its request to the web server at that IP address, which returns the web page (Fig. 2) [[3]].

### What does DNS cache, and where?

- The DNS resolver caches two things, or keeps a copy of them: the `example.com` name servers and the IP address [[2]] [[3]].
- If the IP address is still in the cache, the resolver returns it right away and skips steps 2 to 4 (Fig. 2) [[3]].
- If only the name servers are still in the cache, the resolver skips steps 2 and 3 and asks an `example.com` name server (Fig. 2) [[2]].
- The resolver keeps this cache on its own servers, so everyone who uses that resolver shares it.
- Browsers and operating systems can also keep their own copy of the IP address, usually for a short time.

### What is a TTL, and how does it affect changes?

![After a record changes, the resolver keeps returning the old IP address until the TTL expires](img/dns-ttl-change.svg)

*Fig. 3. A record with a TTL of 300 seconds changes, but users get the old value until the TTL expires.*

- A DNS record is an entry for a domain name, such as one that says which IP address the name leads to [[1]].
- The TTL (time to live) of a record is how long, in seconds, a DNS resolver can keep it in its cache [[5]].
- The domain owner sets the TTL of each record, and resolvers follow it when they cache that record [[3]] [[6]].
- When the TTL expires, the resolver asks the name server for the record again and gets its current value (Fig. 3) [[7]].
- After a domain owner changes a record, a resolver that cached the old record keeps using it until the TTL expires (Fig. 3) [[6]].
- With a long TTL, answers come from the cache more often. This is faster and cheaper, but changes reach users later [[5]].
- With a short TTL, resolvers notice changes sooner, but they send more queries, which raises the domain owner's cost [[5]].
- AWS recommends a TTL between 60 and 172,800 seconds (two days) [[5]].

| Question | Original DNS record, on the name server | Cached DNS record, on a resolver or device |
|---|---|---|
| What is it? | The official entry for the domain name | A temporary copy of the official entry |
| Where is it kept? | On the domain's authoritative name servers | On each resolver that looked up the domain name, or on the user's own device |
| Who can change it? | The domain owner, who can edit it at any time | Nobody edits it; the resolver replaces it with a new copy after the TTL expires |
| How long does it last? | Until the domain owner changes or deletes it | Until its TTL expires |
| How many are there? | One official version | Many: one for each resolver that looked up the domain name |

## What Route 53 is

### What is Amazon Route 53?

- Amazon Route 53 is AWS's DNS service: it translates domain names, such as `example.com`, into IP addresses [[8]] [[9]].
- Route 53 has three main functions: registering domain names, answering DNS queries and running health checks [[8]].
- A health check is an automated request that Route 53 sends to a resource, such as a web server, to verify that it works [[8]].
- A domain owner can use the three functions of Route 53 together, or only the ones the domain needs [[8]].
- For a domain that uses Route 53 as its DNS service, the authoritative name servers are Route 53 name servers [[1]].
- Route 53 has DNS servers around the world, and each DNS query is answered from the best location for network conditions [[9]].
- Route 53 only answers the DNS query. The browser then contacts the web server directly, without going through Route 53 [[2]].

### How do you register a domain?

![The domain owner buys a name through Route 53, which creates a hosted zone and sends the details to the registrar and then the registry](img/route-53-domain-registration.svg)

*Fig. 4. How a domain owner registers `example.com` through Route 53.*

- Step 1: The domain owner searches in Route 53 for a domain name that nobody else has registered (Fig. 4) [[10]].
- Step 2: The domain owner buys the domain name for one or more years, and enters their own contact details (Fig. 4) [[11]].
- Step 3: Route 53 creates a hosted zone, which holds the domain's DNS records, and adds four name servers to the domain (Fig. 4) [[10]].
- Step 4: Route 53 sends the domain's details to a registrar, a company accredited to process registrations (Fig. 4) [[1]] [[10]].
- Step 5: The registrar sends the details to the registry, the company that manages a TLD, such as Verisign for `.com` (Fig. 4) [[1]] [[10]].
- Route 53 renews a domain automatically, usually every year, unless the domain owner turns automatic renewal off [[12]].
- A registered domain name can't be changed or refunded, so the domain owner should check its spelling before paying [[11]].
- Registering a domain and running its DNS are separate services, so a domain owner can use a different company for each [[10]].
- A domain registered with another company can also use Route 53 for DNS, without moving its registration to Route 53 [[10]].

### What is a hosted zone?

- A hosted zone is a container for the DNS records of one domain, such as `example.com`, and its subdomains [[13]].
- A hosted zone has the same name as its domain: the hosted zone for `example.com` is also called `example.com` [[13]].
- A hosted zone isn't a physical place, such as an Availability Zone. "Zone" here means one part of the DNS system.
- Each DNS record in a hosted zone says where to send traffic, such as `www.example.com` to the IP address `192.0.2.44` [[1]].
- Route 53 name servers store the hosted zone and use its DNS records to answer DNS queries about the domain [[1]].
- When a domain is registered through Route 53, Route 53 creates the domain's hosted zone automatically [[14]].
- When a domain is registered with another company, the domain owner creates the hosted zone in Route 53 [[14]].
- The domain owner then gives that company the hosted zone's four name servers, so that DNS queries reach Route 53 [[9]].

### How do public and private hosted zones differ?

![A browser on the internet gets answers only from the public hosted zone, while an app server in the VPC gets the database's IP address from the private hosted zone](img/route-53-public-private-hosted-zones.svg)

*Fig. 5. A public and a private hosted zone for `example.com`, and who gets answers from each one.*

- A public hosted zone contains DNS records that say how to route traffic on the internet (Fig. 5) [[13]].
- A VPC (virtual private cloud) is a private network that an AWS customer creates for their own AWS resources.
- A private hosted zone contains DNS records that say how to route traffic inside one or more VPCs (Fig. 5) [[13]].
- The AWS customer chooses which VPCs to associate with a private hosted zone, and can add more VPCs later [[15]].
- A private hosted zone suits internal names, such as `db.example.com` for a database that only app servers use (Fig. 5) [[15]].
- Split-view DNS means having a public and a private hosted zone with the same name, such as `example.com` (Fig. 5) [[16]].
- With split-view DNS, one name can lead internet users to one server and resources in the VPC to another server [[16]].
- If a name is missing from the private hosted zone, a query from the VPC fails by default, even if the public one has it [[16]].

| Question | Public hosted zone | Private hosted zone |
|---|---|---|
| Which traffic do its DNS records route? | Traffic on the internet | Traffic inside the associated VPCs |
| Who can get answers from it? | Anyone on the internet | Resources in the associated VPCs, or in a company network connected to them through Route 53 |
| What is it typically used for? | A public website, such as `www.example.com` | An internal resource, such as a database at `db.example.com` |
| Does Route 53 charge for its DNS queries? | Yes, for most queries | No, for most queries |

### What do you pay for in Route 53?

![Route 53 charges for a domain registration, a hosted zone, DNS queries and a health check from January to March](img/route-53-billing.svg)

*Fig. 6. What Route 53 charges in the first three months for a domain registered on January 15.*

- Route 53 has no upfront fees or minimum commitment: AWS customers pay only for what they use [[17]].
- Each hosted zone costs $0.50 a month for the first 25 in an AWS account, and $0.10 a month for each additional one (Fig. 6) [[17]].
- A hosted zone is billed for the full month, even if it's created mid-month, unless it's deleted within 12 hours (Fig. 6) [[17]].
- Most DNS queries to a public hosted zone are standard queries: $0.40 per million for the first billion each month (Fig. 6) [[17]].
- DNS queries cost $0.60 per million or more if Route 53 picks the answer by the user's location or network delay [[17]].
- Domain registration is charged per year, and the price depends on the TLD, such as `.com` or `.org` (Fig. 6) [[17]].
- Health checks start at $0.50 a month each, but the first 50 for resources in the same AWS account are free (Fig. 6) [[17]].
- For example, one hosted zone and two million standard queries cost $1.30 in February ($0.50 + $0.80) (Fig. 6).

## Records

### What is a DNS record?

![A DNS record with its four parts: the name www.example.com, the type A, the value 192.0.2.44 and a TTL of 300 seconds](img/dns-record-parts.svg)

*Fig. 7. The four main parts of a DNS record.*

- A DNS record is an entry in a hosted zone that tells DNS how to route traffic for one domain name [[18]].
- The name of a DNS record is the domain or subdomain that the record applies to, such as `www.example.com` (Fig. 7) [[18]].
- The type of a DNS record says what kind of information it holds. Type A, for example, holds an IPv4 address (Fig. 7) [[19]].
- The value of a DNS record is the answer that DNS returns, such as the IP address `192.0.2.44` (Fig. 7).
- The TTL of a DNS record is how many seconds a DNS resolver can keep the record in its cache (Fig. 7) [[5]].
- Every record's name must end with its hosted zone's name: `www.example.com` can go in the `example.com` hosted zone [[18]].
- One domain name can have records of several types, such as an A record for its website and an MX record for its email.

### Which record types are the most common?

- A and AAAA records both lead to an IP address: an A record holds an IPv4 address, and an AAAA record an IPv6 address [[19]].
- A CNAME record leads from one domain name to another domain name, instead of to an IP address [[19]].
- An MX record names the servers that receive a domain's email, and the order in which to try them [[19]].
- A TXT record holds text, which other companies often use to check who controls a domain.
- An NS record lists the authoritative name servers that answer DNS queries for a hosted zone [[19]].
- An SOA (start of authority) record holds information about a hosted zone, such as the administrator's email address [[21]].
- Route 53 creates the NS and SOA records of a public hosted zone, and the domain owner rarely needs to change them [[21]].

| Record type | What does its value hold? | Example name | Example value |
|---|---|---|---|
| A | An IPv4 address | `www.example.com` | `192.0.2.44` |
| AAAA | An IPv6 address | `www.example.com` | `2001:db8:85a3::abcd:1:2345` |
| CNAME | Another domain name | `shop.example.com` | `stores.example.net` |
| MX | A priority (the lowest number goes first) and an email server's name | `example.com` | `10 mail.example.com` |
| TXT | Text in quotation marks | `example.com` | `"verification-code=abc123"` |
| NS | The names of the hosted zone's name servers | `example.com` | `ns-2048.awsdns-64.com`, and three more |

### What is the zone apex, and why can't it have a CNAME record?

- The zone apex is the domain that a hosted zone was created for, with nothing added in front, such as `example.com` [[20]].
- In the `example.com` hosted zone, `www.example.com` isn't the zone apex, because it has `www` in front.
- If a hosted zone was created for a registered domain, that registered domain is the zone apex (Fig. 1).
- If a subdomain such as `dev.example.com` has its own hosted zone, the subdomain is that hosted zone's zone apex [[20]].
- The zone apex of a public hosted zone has an NS record and an SOA record, which Route 53 creates [[21]].
- A CNAME record can't coexist with any other record for the same domain or subdomain [[19]].
- The zone apex can't have a CNAME record, because it already has the NS and SOA records [[19]].

### What is an alias record?

- A domain owner may want `example.com` to lead to a load balancer, which spreads requests across several servers [[22]].
- An A record can hold the load balancer's IP address, but the record is out of date if that IP address changes.
- A CNAME record can hold the load balancer's domain name instead, but `example.com` can't have one if it's the zone apex [[19]].
- An alias record solves both problems: it's allowed at the zone apex, and it keeps up with IP address changes [[20]].
- An alias record is a Route 53 extension to DNS: it points to an AWS resource, but it returns an IP address [[20]].
- An alias record has a standard type, such as A, so it can coexist with the NS and SOA records at the zone apex [[20]].
- An alias record can also lead to other AWS resources, such as an S3 bucket that hosts a website [[20]].
- Route 53 doesn't charge for DNS queries to an alias record that leads to an AWS resource [[20]].
- The table below shows which records can coexist when a domain owner leads a domain name to a load balancer.

| Domain name | Records it already has | Record the domain owner adds | Can they coexist? |
|---|---|---|---|
| `www.example.com` | None, because `www.example.com` isn't the zone apex and the domain owner hasn't added any | CNAME: `lb1-1234.us-east-2.elb.amazonaws.com` | ✅ Yes, the CNAME record is the only record |
| `example.com` | NS and SOA, which Route 53 created automatically because `example.com` is the zone apex | CNAME: `lb1-1234.us-east-2.elb.amazonaws.com` | ❌ No, a CNAME record can't coexist with the NS and SOA records |
| `example.com` | NS and SOA, which Route 53 created automatically because `example.com` is the zone apex | A (alias): the load balancer | ✅ Yes, an A record can coexist with the NS and SOA records |

### How do alias and CNAME records differ?

![With a CNAME record, the resolver looks up two names to get the load balancer's IP address; with an alias record, it looks up one](img/route-53-alias-vs-cname.svg)

*Fig. 8. How a DNS resolver gets a load balancer's IP address with a CNAME record and with an alias record.*

- Alias and CNAME records can both lead from a subdomain, such as `www.example.com`, to a load balancer (Fig. 8) [[20]].
- With a CNAME record, Route 53 returns another domain name, so the resolver must look up that name too (Fig. 8) [[20]].
- With an alias record, Route 53 finds the load balancer's IP address itself and returns it right away (Fig. 8) [[20]].
- An alias record suits a domain that leads to an AWS resource; a CNAME record suits one that leads outside AWS.

| Question | Alias record | CNAME record |
|---|---|---|
| Where can it lead? | To selected AWS resources, or to another record of the same type in the same hosted zone | To any domain name, inside or outside AWS |
| Can it be used at the zone apex, such as `example.com`? | Yes, unless it leads to a CNAME record | No, only for subdomains that aren't a zone apex, such as `www.example.com` |
| What does the DNS resolver receive from Route 53? | The IP address | Another domain name, which the resolver must look up next |
| Does Route 53 charge for its DNS queries? | No, if it leads to an AWS resource | Yes |
| Who sets its TTL? | Route 53, which uses the TTL of the AWS resource or record that the alias leads to | The domain owner |
| Is it part of standard DNS? | No, it's an extension specific to Route 53 | Yes |

## Sources

1. [Route 53 Developer Guide: Amazon Route 53 concepts][1]
    - What are DNS, a domain name, an IP address and a DNS query?
    - What are a top-level domain and a subdomain?
    - What are a DNS resolver, an authoritative name server and a record?
    - What are a registrar and a registry?
    - What do Route 53 name servers store?
2. [Route 53 Developer Guide: How internet traffic is routed to your website or web application][2]
    - Which servers does a DNS resolver ask, and in what order?
    - What does the resolver cache?
    - Does web traffic go through Route 53?
3. [AWS: What is DNS?][3]
    - How is DNS like a phone book?
    - What happens after the browser gets the IP address?
    - What does the resolver do if it has the IP address cached?
4. [Route 53 Developer Guide: DNS domain name format][4]
    - What is a label, and how long can a domain name be?
5. [Route 53 Developer Guide: Best practices for Amazon Route 53 DNS][5]
    - What is a TTL, and which values does AWS recommend?
    - What are the trade-offs between a short and a long TTL?
6. [Route 53 Developer Guide: Values specific for simple records][6]
    - Who sets a record's TTL?
    - Why do changes take longer with a longer TTL?
7. [Route 53 Developer Guide: Making Route 53 the DNS service for a domain that's in use][7]
    - What happens when a TTL expires?
8. [Route 53 Developer Guide: What is Amazon Route 53?][8]
    - What are the main functions of Route 53?
    - What is a health check?
9. [Amazon Route 53 FAQs][9]
    - Where are the Route 53 DNS servers?
    - How does a domain registered with another company start using Route 53?
10. [Route 53 Developer Guide: How domain registration works][10]
    - What happens when a domain owner registers a domain?
    - Can a domain registered elsewhere use Route 53?
11. [Route 53 Developer Guide: Registering a new domain][11]
    - What does a domain owner enter to register a domain?
    - Can a registered domain name be changed or refunded?
12. [Route 53 Developer Guide: Renewing registration for a domain][12]
    - Does Route 53 renew domains automatically?
13. [Route 53 Developer Guide: Working with hosted zones][13]
    - What is a hosted zone, and what are its two types?
14. [Route 53 Developer Guide: Working with public hosted zones][14]
    - Who creates a public hosted zone?
15. [Route 53 Developer Guide: Working with private hosted zones][15]
    - How does a private hosted zone work?
    - Who can get answers from a private hosted zone?
16. [Route 53 Developer Guide: Considerations when working with a private hosted zone][16]
    - What is split-view DNS?
    - What happens if a name isn't in the private hosted zone?
17. [Amazon Route 53 pricing][17]
    - What do hosted zones, DNS queries, domains and health checks cost?
18. [Route 53 Developer Guide: Working with records][18]
    - What is a DNS record, and what does it include?
    - Which names can the records in a hosted zone have?
19. [Route 53 Developer Guide: Supported DNS record types][19]
    - What does each record type hold?
    - Why can't a CNAME record be used at the zone apex?
20. [Route 53 Developer Guide: Choosing between alias and non-alias records][20]
    - What is the zone apex?
    - What is an alias record, and where can it lead?
    - How do alias and CNAME records differ?
21. [Route 53 Developer Guide: NS and SOA records for a public hosted zone][21]
    - Which records does Route 53 create automatically?
22. [Route 53 Developer Guide: Routing traffic to an ELB load balancer][22]
    - Which record leads the zone apex to a load balancer?

[1]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/route-53-concepts.html
[2]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-dns-service.html
[3]: https://aws.amazon.com/route53/what-is-dns/
[4]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DomainNameFormat.html
[5]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/best-practices-dns.html
[6]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-values-basic.html
[7]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/migrate-dns-domain-in-use.html
[8]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html
[9]: https://aws.amazon.com/route53/faqs/
[10]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-domain-registration.html
[11]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-register.html
[12]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-renew.html
[13]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html
[14]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/AboutHZWorkingWith.html
[15]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-private.html
[16]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-considerations.html
[17]: https://aws.amazon.com/route53/pricing/
[18]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/rrsets-working-with.html
[19]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html
[20]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html
[21]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/SOA-NSrecords.html
[22]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-elb-load-balancer.html
