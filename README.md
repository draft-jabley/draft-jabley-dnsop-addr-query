<!-- regenerate: off (background section added by hand) -->

# The ADDR Pseudo Query Type

This is the working area for the individual Internet-Draft, "The ADDR Pseudo Query Type".

* [Editor's Copy](https://draft-jabley.github.io/draft-jabley-dnsop-addr-query/#go.draft-jabley-dnsop-addr-query.html)
* [Datatracker Page](https://datatracker.ietf.org/doc/draft-jabley-dnsop-addr-query)
* [Individual Draft](https://datatracker.ietf.org/doc/html/draft-jabley-dnsop-addr-query)
* [Compare Editor's Copy to Individual Draft](https://draft-jabley.github.io/draft-jabley-dnsop-addr-query/#go.draft-jabley-dnsop-addr-query.diff)

## Background

A QTYPE to request all available addresses at once. Based on the TYPE65535 functionality implemented on Cloudflare's authoritative DNS servers.

    [monster:~]% dig @barbara.ns.cloudflare.com strandkip.nl TYPE65535 +dnssec +multiline +norec
    
    ; <<>> DiG 9.18.19 <<>> @barbara.ns.cloudflare.com strandkip.nl TYPE65535 +dnssec +multiline +norec
    ; (6 servers found)
    ;; global options: +cmd
    ;; Got answer:
    ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 32279
    ;; flags: qr aa; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 1
    
    ;; OPT PSEUDOSECTION:
    ; EDNS: version: 0, flags: do; udp: 1232
    ;; QUESTION SECTION:
    ;strandkip.nl.		IN TYPE65535
    
    ;; ANSWER SECTION:
    strandkip.nl.		300 IN A 104.18.6.53
    strandkip.nl.		300 IN A 104.18.7.53
    strandkip.nl.		300 IN AAAA 2606:4700::6812:635
    strandkip.nl.		300 IN AAAA 2606:4700::6812:735
    strandkip.nl.		300 IN RRSIG A 13 2 300 (
    				20231011122058 20231009102058 34505 strandkip.nl.
    				zHvYVrTWFX+If6UYy7tQYGxZAr6IkIdUHts27PAMI2e4
    				CHF1HnR2sehtBHVz8oJdt1R6wU6cWoICbnwVlcJ+wA== )
    strandkip.nl.		300 IN RRSIG AAAA 13 2 300 (
    				20231011122058 20231009102058 34505 strandkip.nl.
    				AGQtxW5iCzVIgMEtndTEIMDaxPR7kfVOTxApO+HZHdnk
    				saMhbiIqLrbBGO4VNXzFP5vEEwmvYhgukAdRwJW9nA== )
    
    ;; Query time: 3 msec
    ;; SERVER: 2606:4700:50::adf5:3af8#53(barbara.ns.cloudflare.com) (UDP)
    ;; WHEN: Tue Oct 10 11:20:58 UTC 2023
    ;; MSG SIZE  rcvd: 345
    
    [monster:~]%

## Contributing

See the
[guidelines for contributions](https://github.com/draft-jabley/draft-jabley-dnsop-addr-query/blob/main/CONTRIBUTING.md).

The contributing file also has tips on how to make contributions, if you
don't already know how to do that.

## Command Line Usage

Formatted text and HTML versions of the draft can be built using `make`.

```sh
$ make
```

Command line usage requires that you have the necessary software installed.  See
[the instructions](https://github.com/martinthomson/i-d-template/blob/main/doc/SETUP.md).
