For a ParaDB installation on your local machine, only a few requirements are required:

- Docker
- Docker Compose

For details on installing these prerequisites, visit the developers documentation.

---

## Starting the ParaDB container on localhost

To start the ParaDB and Blast containers on localhost, run the following commands:

```
$ wget https://goo.gl/bNecPA -O docker-compose.yml
$ docker-compose up -d
```

## Configuring the local hosts

An additional step must be performed for local ParaDB operation. The operating system hosts file should point the domain of the ParaDB to the local IP (127.0.1.1) of the machine.

Open the hosts file of your operating system with a text editor and add the following line (in Linux, the file will be in / etc / hosts):

127.0.1.1          {tab}         paracoccidioides.com
