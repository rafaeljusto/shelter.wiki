This section describes the project design, that was created with the objectivity to have great performance and easy-to-use interface. The main idea of this project is to make it easy for a registry or a provider to control your client's DNS servers, helping them to configure them correctly.

# Scan

The core of this project is the domain scan system, that is responsible for checking the DNS and DNSSEC configuration of each domain registered in the Shelter's database. Each time that the scan job is started, an algorithm select the domains to be checked, giving priority for the domains that already had problems in the last check.

![Scan Diagram](http://dnsshelter.s3-website-sa-east-1.amazonaws.com/img/scan-diagram.png)

