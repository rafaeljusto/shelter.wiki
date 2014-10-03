To make it easy to register multiple domains at once via the web interface a CSV upload service was developed (idea from to Jan Alvarado, nic.hn). As the CSV needs to have a fixed number of fields, will be allowed the maximum of 6 nameservers, 2 DS records and 3 owners. The format of the CSV file is described bellow.

CSV should respect the following format on each line:

```
fqdn,ns1,ns2,ns3,ns4,ns5,ns6,ds1,ds2,owner1,owner2,owner3
```

Where ns1, ns2, ns3, ns4, ns5, ns6 have the following format:

```
host$ipv4$ipv6
```

And for ds1, ds2 have the following format:

```
keytag$algorithm$digestType$digest
```

CSV example:

```
example1.com,ns1.example1.com$127.0.0.1$::1,ns2.example1.com$127.0.0.2$::2,,,,,123$5$1$EAA0978F38879DB70A53F9FF1ACF21D046A98B5C,,test@example1.com$en-us,,
example2.com,ns1.example1.com,ns2.example1.com,,,,,,,,,
```