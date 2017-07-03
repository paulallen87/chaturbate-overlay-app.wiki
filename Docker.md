# Setup

### Install Docker

```shell
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install -y docker-ce
```

# Run The Prebuilt Image

### Helper Script

```shell
sh bin/docker/run.sh
```

### Manually

```
docker run \
  -ti \
  --name=cb-overlay-app \
  --cap-add=SYS_ADMIN \
  --publish=8080:8080 \
  paulallen87/chaturbate-overlay-app
```

# Build Your Own Image From Source

### Clone The Source

```
mkdir chaturbate-overlay-app
cd chaturbate-overlay-app
git clone https://github.com/paulallen87/chaturbate-overlay-app.git .
```

### Build The Image

```shell
docker build --tag MY-IMAGE-NAME .
```

### Run The Image

```
docker run \
  -ti \
  --name=cb-overlay-app \
  --cap-add=SYS_ADMIN \
  --publish=8080:8080 \
  MY-IMAGE-NAME
```

