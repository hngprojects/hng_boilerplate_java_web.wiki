# Dora exporter Setup

DORA Exporter is 

## Creating the DORA Exporter
......

### Setting up the Exporter with Prometheus
- In your `prometheus.yml` file, add the below configuration:
```

```

- Save and Exit the file

- Restart Prometheus to apply the changes
```
sudo systemctl restart prometheus.service
```

- Navigate to the Prometheus UI. Under status > targets, and you should see the Dora Exporter being monitored



## Install using the apt repository

Before you install Docker Engine for the first time on a new host machine, you need to set up the Docker repository. Afterward, you can install and update Docker from the repository.

Step one: Update your machine
```
sudo apt-get update
```

Step two: Add Docker's Official GPG key
```
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Step three: Add the repository to Apt sources
```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Step four: Update your machine
```
sudo apt-get update
```

Step five: Install docker package
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Step six: Verify that docker engine have successfully installed
```
sudo docker run hello-world
```