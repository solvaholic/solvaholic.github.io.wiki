@solvaholic's notes about network flow monitoring with pfSense, softflowd, Elasticsearch, Logstash, and Kibana.

For our purposes, "Elasticsearch+Logstash+Kibana" is the same as "ELK" is the same as "Elastic Stack".

# Netflow monitoring with pfSense and Elastic Stack

- [_Network Flow Analysis_](https://nostarch.com/networkflow) by [Michael W Lucas](https://www.michaelwlucas.com/)
- [_Ubuntu Server Guide_ for Xenial (16.04)](https://help.ubuntu.com/16.04/serverguide/index.html)
- [A web search for 'elasticsearch kibana softflowd pfsense'](https://duckduckgo.com/?q=elasticsearch+kibana+softflowd+pfsense&ia=web)
- [_Elasticsearch Reference_](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [_Logstash Reference_](https://www.elastic.co/guide/en/logstash/current/index.html)
- [_Kibana User Guide_](https://www.elastic.co/guide/en/kibana/current/index.html)
- [The _Exporting NetFlow with softflowd_ wiki](https://doc.pfsense.org/index.php/Exporting_NetFlow_with_softflowd)

## Software

- Ubuntu Xenial (16.04) Server
- Elastic Stack (ELK) (Elasticsearch, Logstash, and Kibana)
- pfSense

## Hardware

Your pfSense firewall hardware is your business. The one I'm testing with has more RAM and CPU than it needs but has cheap NICs. It runs up-to-date community edition and I install packages via the built-in package manager.

I'm running Elastic Stack stack on a virtual machine with 4GB RAM, 1 vCPU, and one network interface bridged to the LAN. This configuration worked well enough for netflow monitoring on my home network.

If you're going to do more with your Elastic Stack then probably follow [elastic's recommendation to use at least 8GB RAM and however many cores you can](https://www.elastic.co/guide/en/elasticsearch/guide/current/hardware.html).

## Elastic Stack install

### Update everything

    sudo apt update && sudo apt upgrade -y

### Clean things up a bit

This server's only available on the LAN but it'll hold some data I'd rather not misplace or hand out at the door. If you run these commands, remember to use your own username and network address.

```
sudo sed -Ei 's#^.+/run/shm.+$#tmpfs /run/shm tmpfs defaults,noexec,nosuid 0 0#' /etc/fstab
echo 'Nothing to see here.' | sudo tee /etc/issue.net
sudo sed -Ei 's/^session.+motd.+$/# &/' /etc/pam.d/sshd
echo 'AllowUsers roger' | sudo tee -a /etc/ssh/sshd_config
sudo sed -Ei 's/^PermitRootLogin.+$/PermitRootLogin no/' /etc/ssh/sshd_config
```

_TODO: Initially I set `AllowUsers roger@192.168.86.?` in `sshd_config`, but I removed the `@192.168.86.?` after I had trouble logging in. Will need to explore that later._

What do those commands do?

- Edit `/etc/fstab` - I'm really not sure. I saw [this recommendation](https://www.techrepublic.com/article/how-to-harden-ubuntu-server-16-04-security-in-five-steps/) and wanted to try it. Read more about fstab(5) and those mount(8) options in their manpages.
- Edit `/etc/issue.net` - Change the message that displays before a shell login prompt. issue.net(5).
- Edit `/etc/pam.d/sshd` - Stop pam(7) from showing the message of the day. (motd(5)).
- Edit `/etc/ssh/sshd_config` - Restrict which users are allowed to login via SSH. sshd_config(5).

You don't have to `apt autoremove` but I try to make a habit of it. Anyway, reboot after you make all those changes.

```
sudo apt autoremove -y
sudo reboot now
```

### Install Java

> [Elasticsearch requires at least Java 8.](https://www.elastic.co/guide/en/elasticsearch/reference/current/_installation.html#_installation)

    sudo apt install -y openjdk-8-jre-headless

Why not use `openjdk-9-jre`? [Because](https://github.com/elastic/elasticsearch/issues/28780#issuecomment-367891072).

### Install Elasticsearch, Logstash, and Kibana

For details and instructions, find documentation linked from the elastic.co [downloads](https://www.elastic.co/downloads) and [products](https://www.elastic.co/products) pages.

```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
sudo apt update
```

```
sudo apt install elasticsearch
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch.service
sudo systemctl start elasticsearch.service
```

```
sudo apt install logstash kibana
sudo systemctl daemon-reload
sudo systemctl enable logstash.service kibana.service
sudo systemctl start logstash.service kibana.service
```

## ELK server configuration

I had no idea how to set this up, so I' worked from [a guide on extelligenceblog.it](https://extelligenceblog.it/2017/10/18/elasticstack-elk-and-pfsense-firewall-ip-traffic-statistics-with-netflow/), which references [a separate guide on setting up your ELK stack](https://extelligenceblog.it/2017/07/14/elastic-stack-suricata-idps-and-pfsense-firewall-part-2-elasticstack-installation-and-config/).

### Configure Elasticsearch

You _shouldn't_ need to do anything to configure Elasticsearch right now. The package includes default configuration files in `/etc/elasticsearch`.

### Configure Kibana

```
sudo sed -Ei 's/^server\.port.+$/server.port: 5601/' /etc/kibana/kibana.yml
sudo sed -Ei 's/^server\.host.+$/server.host: "0.0.0.0"/' /etc/kibana/kibana.yml
```

### Configure Logstash

```
cat <<EOM | sudo tee /etc/logstash/conf.d/01-inputs.conf
#tcp syslogs stream via 5140
input {
 tcp {
 type => "syslog"
 port => 5140
 }
}
#udp syslogs stream via 5140
input {
 udp {
 type => "syslog"
 port => 5140
 }
}
EOM

cat <<EOM | sudo tee /etc/logstash/conf.d/30-outputs.conf
output {
elasticsearch {

hosts => localhost

index => "logstash-%{+YYYY.MM.dd}" }
# stdout { codec => rubydebug }
}
EOM
```

### Configure the Logstash Netflow module

First, run this to set up the module:

    sudo /usr/share/logstash/bin/logstash --modules netflow --setup --path.settings /etc/logstash

Then add the netflow module to the `modules:` section of your `/etc/logstash/logstash.yml`:

```
modules:
  - name: netflow
    var.input.udp.port: 2055
```
If you are debugging the install and haven't turned SSL on yet, the 7.x version of ELK expects to have it running. So you will need to add a couple more lines to the `/etc/logstash/logstash.yml` file. Just make sure you remove the lines after your debugging is complete so that you can turn on SSL. 
```
modules:
  -name: netflow
   var.input.udp.port: 2055
   var.kibana.ssl.enabled: false
   var.elasticsearch.ssl.enabled: false
```
### Restart services

    sudo systemctl restart elasticsearch kibana logstash
    sudo systemctl status elasticsearch kibana logstash
    
It may take a few moments for everything to start up. Be patient.

If you don't see an open udp port on 2055 then the service didn't really start. Go hunting in the logs (/var/log/syslog) to see why. Often the problem is that you first started the logstash service as root, which then created a bunch of permissions set to root. And then you tried to start logstash as a service with systemctl which runs the logstash service under the user logstash who doesn't have root permissions. If you have this problem, you'll see logstash failing to start and complaining that it can't write to: /var/lib/logstash or /var/log/logstash or a log file named logstash-slowlog-plain.log and the lock file. Fix the permissions on those directories and files with
```
sudo chown logstash:logstash /var/lib/logstash
sudo chown logstash:logstash /var/lib/logstash/.lock
sudo chown logstash:logstash /var/log/logstash
sudo chown logstash:logstash /var/log/logstash/logstash-slowlog-plain.log
```

## pfSense configuration

Use the web UI to install the `softflowd` package on your pfSense firewall.

Configure `softflowd` in Services > softflowd:

- Select which interfaces to monitor. I selected WAN.
- Enter your ELK server IP address for _Host_.
- Enter `2055` for _Port_.
- Select _Netflow version_ `9`.
- Set _Flow Tracking Level_ to `Full`.
- Click _Save_.

## Get a box of tissues

It will probably take a few minutes before `softflowd` starts exporting flows to your Elastic Stack. Go do something else for half an hour then come back to `http://[yourhost]:5601` and start looking around the dashboards.

> Also, it's normal to cry the first time to see what's really traversing your network. It's normal. Just have a good bawl, clean up, and get to work. -- [@mwlauthor](https://twitter.com/mwlauthor/status/997915247267778560)

## Lock the door

If you're following along then you've noticed you're using HTTP to access Kibana, and anyone can access it.

### Access Kibana via HTTPS

See `server.ssl.enabled` in [the Kibana settings doc](https://www.elastic.co/guide/en/kibana/current/settings.html).

### Put a password on it

Read [the _Install X-Pack_ guide](https://www.elastic.co/downloads/x-pack) to see how to install X-Pack for Elasticsearch and Kibana and configure passwords.
