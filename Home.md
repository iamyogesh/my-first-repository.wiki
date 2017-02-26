**Monitoring With Collectd And Kibana**

To monitor the cpu, memory,load usage using ELK and collectd plugin

https://mtalavera.wordpress.com/2015/02/16/monitoring-with-collectd-and-kibana/


**collectd documenation* *

https://collectd.org/documentation/manpages/collectd.conf.5.shtml

* _how to do_

install collectd plugin

step 1) vi /etc/collectd/collectd.conf

Add the configuration like

LoadPlugin network
<Plugin network>
        Server "192.168.1.43" "25826"
</Plugin>
LoadPlugin memory

step 2:
Add the 25826 port number in logstash configuration so that it will listen to the collectd port to collectd data

