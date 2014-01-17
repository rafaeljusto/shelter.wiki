The REST API allows creating, updating and deleting a domain from the Shelter system. Bellow you will find the supported URIs.

# /domain/{FQDN}

## Create domain

Example:
```http
PUT /domain/example.com.br. HTTP/1.1
Accept: application/shelter+json
Accept-Language: en-us
Accept-Charset: utf-8
Authorization: shelter 1:3EAo0j935bpx/2dOurDvDK2Uw5A=
Content-Type: application/shelter+json
Content-Length: 385
Content-MD5: +dX0qIZFJIZygghjGuwAqg==
Date: Fri, 17 Jan 2013 15:11:31 BRT
```

```json
{
  "nameservers": [
    {
      "host": "ns1.example.com.br.",
      "ipv4": "192.0.2.1",
      "ipv6": "fc00::1"
    },
    {
      "host": "ns2.example.com.br.",
      "ipv4": "192.0.2.2",
      "ipv6": "fc00::2"
    },
  ],
  "dsset": [
    {
      "keytag": 48681,
      "algorithm": 7,
      "digest": "42CD908170D80FCD5B42F83A43166EE348785263",
      "digestType": 1
    }
  ]
}
```

## Update domain

## Retrieve domain

## Remove domain

# /domains

## Retrieve domain