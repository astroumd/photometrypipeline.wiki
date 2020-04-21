## 1) Using Docker

* If you already have docker installed and configured to work with volumes and X forwarding, you can use the command:

      $ docker run -it -v /path/to/your/data/directory/ -e IPADDRESS:0.0 --name photopipe joedurbak/photopipe

