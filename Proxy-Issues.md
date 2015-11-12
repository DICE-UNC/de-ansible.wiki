Docker proxy settings are located in /etc/sysconfig/docker
the content is the following:

```
export HTTP_PROXY=http://gateway.ad.renci.org:8080
export HTTPS_PROXY=http://gateway.ad.renci.org:8080
```
After adding this commands such as docker search and docker pull work

for git per user settings are in ~/.gitconfig, these are referred to as global settings
system wide settings are in /etc/gitconfig and I prefer them since they are truly global
```
[http]
        proxy = http://gateway.ad.renci.org:8080/
[https]
        proxy = http://gateway.ad.renci.org:8080/
```





Clojure seems to complain about not being able to download jars, possibly need to update the maven proxy in settings.xml for the ansible user

```xml



 <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                              http://maven.apache.org/xsd/settings-1.0.0.xsd">
          <localRepository/>
          <interactiveMode/>
          <usePluginRegistry/>
          <offline/>
          <pluginGroups/>
          <servers/>
          <mirrors/>
          
        <!-- proxies
   | This is a list of proxies which can be used on this machine to connect to the network.
   | Unless otherwise specified (by system property or command-line switch), the first proxy
   | specification in this list marked as active will be used.
   |-->
  <proxies>
    <!-- proxy
     | Specification for one proxy, to be used in connecting to the network.-->
   
   <proxy>
      <id>httpproxy</id>
      <active>true</active>
      <protocol>http</protocol>
      <host>gateway.ad.renci.org</host>
      <port>8080</port>
      <nonProxyHosts>127.0.0.1|192.168.0.178</nonProxyHosts>
    </proxy>
    <proxy>
      <id>httpsproxy</id>
      <active>true</active>
      <protocol>https</protocol>
      <host>gateway.ad.renci.org</host>
      <port>8080</port>
      <nonProxyHosts>127.0.0.1|192.168.0.178</nonProxyHosts>
    </proxy>
  </proxies>


          <profiles/>
          <activeProfiles/>
        </settings>


```

When building kifshare, you need grunt and npm libraries, which seem to want proxies defined in an entirely different way, through settings in npm.  Per Marcin..


I took the global approach and set the proxy and https-proxy variables in /usr/etc/npmrc

npm config ls -l indicates that /usr is the prefix for your npm install, so /usr/etc/npmrc is the global config file.

I believe that your global module installs will land in /usr/lib/node_modules


so /usr/etc/nmprc contains:

```
proxy = http://gateway.ad.renci.org:8080
https-proxy = http://gateway.ad.renci.org:8080


```