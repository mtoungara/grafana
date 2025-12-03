# grafana

# Installation 

sudo apt-get install -y adduser libfontconfig1 musl

wget https://dl.grafana.com/grafana-enterprise/release/12.3.0/grafana-enterprise_12.3.0_19497075765_linux_amd64.deb

sudo dpkg -i grafana-enterprise_12.3.0_19497075765_linux_amd64.deb

# Post installation 

http://localhost:3000

- Settings ->  Connections 

- Add Data source
  
   - Prometheus
   - PostgreSQL

# source

https://grafana.com/grafana/download?platform=linux

