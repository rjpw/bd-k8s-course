# bd-k8s-course

What worked on Ubuntu 24.04 (not in WSL):

```bash
# installed docker
curl -fsSL https://get.docker.com -o get-docker.sh && sudo sh get-docker.sh
minikube start --driver=docker --extra-config "apiserver.cors-allowed-origins=["http://boot.dev"]"
minikube tunnel --bind-address="127.0.0.2" -c
```

What to do if you are on WSL:


```bash
#TBD
```

Things not to do (i.e. different minikube drivers):


```bash
# don't do this!!!
minikube config set rootless true
minikube start --driver=podman --extra-config "apiserver.cors-allowed-origins=["http://boot.dev"]"
kubectl apply --server-side -f https://github.com/envoyproxy/gateway/releases/download/v1.5.1/install.yaml

# try with k3d ... didn't like podman
k3d cluster create boots-cluster --api-port 6550 --port "8080:80@loadbalancer" --port "8443:443@loadbalancer"
systemctl --user enable --now podman.socket
sudo mkdir -p /var/run && sudo ln -sf /run/user/$UID/podman/podman.sock /var/run/docker.sock
export DOCKER_HOST=unix:///run/user/$UID/podman/podman.sock

```