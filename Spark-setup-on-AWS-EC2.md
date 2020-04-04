### Pyspark setup
After creating an EC2 instance and doing ssh in type following commands.

Update the apt-get to install packages.
`sudo apt-get update`


Installing python3-pip
`sudo apt install python3-pip`


Install java for spark
`sudo apt install default-jre`


Install py4j
`pip3 install py4j`


Install a jupyter notebook
`pip3 install jupyter`



Download Spark
`wget http://archive.apache.org/dist/spark/spark-2.1.1/spark-2.1.1-bin-hadoop2.7.tgz`


unzip the spark
`sudo tar -zxvf spark-2.1.1-bin-hadoop2.7.tgz`


Install find spark
`pip3 install findspark`


Create a jupyter notebook config file
`jupyter notebook --generate-config`


create certification for jupyter notebook config file
`mkdir certs && cd certs`


Creating a certificate
`sudo openssl req -x509 -nodes -days 365 -newkey rsa:1024 -keyout mycert.pem -out mycert.pem` 


Now open up the jupyter config file
```
cd ~/.jupyter/
vim jupyter_notebook_config.py
```

Write following lines in the config file
```
c = get_config()
c.NotebookApp.certfile = u'/home/ubuntu/certs/mycert.pem'
c.NotebookApp.ip = '*'
c.NotebookApp.open_browser = False
c.NotebookApp.port = 8888
```

