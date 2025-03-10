Corporate website needs two components:
- a PHP webserver
- a MariaDB instance

As of March 2025, this is provided by Cyon through a "classical" shared web hosting offer.  

DB as of March 2025:

```
Server version: 10.6.19-MariaDB-cll-lve-log - MariaDB Server
Protocol version: 10 
```

PHP as of March 2025: [CyonPHP-March2025.pdf](https://github.com/user-attachments/files/19163446/CyonPHP-March2025.pdf)

Procedure below will assume you have access to something equivalent.

Data for both components is stored in BorgBase:
- `website-wordpress-db`: database
- `website-files`: static files