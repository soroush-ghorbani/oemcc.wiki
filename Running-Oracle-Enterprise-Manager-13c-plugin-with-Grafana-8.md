OEM 13c does not certify to use Grafana 8. but if you like to use oemcc on Grafana 8 for test purposes, do the following steps:
1-Download the latest version of Grafana depend on your Linux distro
`# wget https://dl.grafana.com/enterprise/release/grafana-enterprise-8.0.2-1.x86_64.rpm`

2-Install or upgrade Grafana 8 software package:
# yum localinstall grafana-enterprise-8.0.2-1.x86_64.rpm
3-Download the latest version of oemcc from following the link:
https://www.oracle.com/enterprise-manager/downloads/grafana-downloads.html
4- install the plugin with the issue below command:
$ grafana-cli --pluginUrl /pathToSource/oracle-emcc-app-2.0.0.zip install oracle-emcc-app

5- edit Grafana configuration file and change the following configurations:
# vi /etc/grafana/grafana.ini

app_mode = development
6-in plugin section of grafanan.ini, add allow loading unsigned plugin
[plugin]

allow_loading_unsigned_plugins = true
7- Save your change and close the file editor and then restart the Grafana service. If you did not have Grafana before, you can enable the service and then start/restart it.
# systemctl restart grafana-server.service

# systemctl enable grafana-server.service
8- After the App has been installed, you need to enable Grafana to work with your Enterprise Manager site.
1.	From the Grafana home page, select Configuration>Plugins.
2.	A list of available Grafana plugins displays.
3.	Choose Oracle Enterprise Manager App from the list.
4.	The Enterprise Manager App Enable and Disable options are displayed.
5.	Click Enable.
9-After that, issue the below command on the OEM side with oracle user to allow Grafana to use OEM facilities:
$ emctl set property -name oracle.sysman.db.restfulapi.grafana.enable -value true -sysman_pwd <your sysman pwd>

$ emctl set property -name oracle.sysman.db.restfulapi.grafana.executesql.repository.query.enable -value true -sysman_pwd <your sysman pwd>

$ emctl set property -name oracle.sysman.db.restfulapi.grafana.executesql.target.query.enable -value true -sysman_pwd <your sysman pwd>

10- Restart grafana service:
# systemctl restart grafana-server.service
11- If you did not integrate OEM and Grafana before, you need some more steps to do.
Login to your Grafana dashboard:
http://ip-address:3000
12- Go to Configuration > Data Sources and click on Add Data Source. A list of all supported data sources will appear. Scroll down and select Oracle Enterprise Manager

13- Select a name and set it as default. then in URL field, enter the OEM URL. Finally, add your username and credential information into Basic Authentication User and Password section and save your change with a click on Save & Test button.

14- God job! now you can access your Oracle Enterprise Manager related dashboards in Grafana 8

