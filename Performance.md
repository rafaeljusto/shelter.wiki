Here you will find the most important performance tests of the Shelter system. There's also other performance tests of low layers of the system, but this tests bellow show more efficiently a macro vision of the system working. All performance tests can be executed in the "testing" directory inside the project.

## Scan

The performance test is using a local DNS server that always answers with
authority, but takes a time to answer, because it signs the zones on-the-fly for the RRSIG
records. On the results bellow "#" represents the number of domains used in the round of
scan and DPS is the number of domains per second that the system could process. For this
results were used 400 concurrent queriers (go routines) each one with an input wait list
that can store 100 domains. The hardware used was an Intel Core i7-2600 3.40GHz with 8GiB
of memory, using the Ubuntu 13.10 (amd64) operational system. All the requests were sent
to a local DNS server.

```
 #       | Total             | DPS  | Memory (MB)
----------------------------------------------------
 10      |       4.727656ms  |   10 |           1.33
 50      |      21.922581ms  |   50 |           2.44
 100     |      38.108105ms  |  100 |           2.28
 500     |     1.063928826s  |  500 |           6.36
 1000    |     1.094325568s  | 1000 |           4.79
 5000    |     1.790971925s  | 5000 |           8.84
 10000   |     9.532850519s  | 1111 |           7.55
 50000   |    33.772397502s  | 1515 |           9.78
 100000  |   1m27.57901475s  | 1149 |          12.64
 500000  |  6m44.081205086s  | 1237 |           9.24
 1000000 | 13m32.216240243s  | 1231 |          19.04
 5000000 | 1h9m48.514012263s | 1193 |           9.25
```

## REST Server

For this tests we started a local REST server with a MongoDB database, the idea is to check the time it takes to perform CRUD operations. On the results bellow "#" represents the number of domains used in the round of CRUD and DPS is the number of domains per second that the REST server could process. The hardware used was an Intel Core i7-2600 3.40GHz with 8GiB of memory, using the Ubuntu 13.10 (amd64) operational system. All the requests were sent to a local REST server.

```
 #       | Operation | Total            | DPS    | Memory (MB)
-----------------------------------------------------------------
 10      | CREATE    |       9.904557ms   |   10 |           0.72
 10      | RETRIEVE  |        6.45931ms   |   10 |           0.95
 10      | DELETE    |      27.739651ms   |   10 |           0.64
 50      | CREATE    |      37.444303ms   |   50 |           0.88
 50      | RETRIEVE  |      27.110573ms   |   50 |           0.73
 50      | DELETE    |      31.057115ms   |   50 |           0.89
 100     | CREATE    |      99.583948ms   |  100 |           0.75
 100     | RETRIEVE  |      48.918644ms   |  100 |           0.99
 100     | DELETE    |       65.22516ms   |  100 |           0.75
 500     | CREATE    |      524.83416ms   |  500 |           1.13
 500     | RETRIEVE  |     183.546238ms   |  500 |           0.61
 500     | DELETE    |     290.834085ms   |  500 |           1.06
 1000    | CREATE    |     996.853413ms   | 1000 |           1.11
 1000    | RETRIEVE  |     499.500251ms   | 1000 |           0.59
 1000    | DELETE    |      674.26448ms   | 1000 |           0.96
 5000    | CREATE    |     4.840790095s   | 1250 |           1.05
 5000    | RETRIEVE  |     2.130314409s   | 2500 |           0.58
 5000    | DELETE    |     2.974321076s   | 2500 |           0.72
 10000   | CREATE    |     8.544001572s   | 1250 |           0.95
 10000   | RETRIEVE  |     4.702886603s   | 2500 |           1.21
 10000   | DELETE    |      6.49720033s   | 1666 |           0.99
 50000   | CREATE    |    42.131538314s   | 1190 |           0.98
 50000   | RETRIEVE  |    23.479362195s   | 2173 |           0.88
 50000   | DELETE    |    32.044360437s   | 1562 |           0.61
 100000  | CREATE    |  1m23.073762817s   | 1204 |           0.80
 100000  | RETRIEVE  |    45.547054031s   | 2222 |           1.06
 100000  | DELETE    |   1m11.59305901s   | 1408 |           0.84
 500000  | CREATE    |   7m52.93901116s   | 1059 |           0.94
 500000  | RETRIEVE  |  3m53.893029389s   | 2145 |           0.84
 500000  | DELETE    |  5m40.273705204s   | 1470 |           1.08
 1000000 | CREATE    |  17m2.129233592s   |  978 |           1.01
 1000000 | RETRIEVE  |   7m44.02656379s   | 2155 |           0.75
 1000000 | DELETE    | 11m27.745509465s   | 1455 |           1.18
 5000000 | CREATE    | 1h16m50.188255368s | 1084 |           0.77
 5000000 | RETRIEVE  | 38m31.775841315s   | 2163 |           0.85
 5000000 | DELETE    | 57m29.602715743s   | 1449 |           0.74
```