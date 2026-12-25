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

## Sources

1. [Route 53 Developer Guide: Amazon Route 53 concepts][1]
    - What are DNS, a domain name, an IP address and a DNS query?
    - What are a top-level domain and a subdomain?
    - What are a DNS resolver, an authoritative name server and a record?
2. [Route 53 Developer Guide: How internet traffic is routed to your website or web application][2]
    - Which servers does a DNS resolver ask, and in what order?
    - What does the resolver cache?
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

[1]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/route-53-concepts.html
[2]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-dns-service.html
[3]: https://aws.amazon.com/route53/what-is-dns/
[4]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DomainNameFormat.html
[5]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/best-practices-dns.html
[6]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-values-basic.html
[7]: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/migrate-dns-domain-in-use.html
