# Breve introdução
Primeiramente usei o [Vagrant](https://www.vagrantup.com/intro). O Vagrant é um provisionador de máquinas virtuais que utiliza softwares de virtualização, como o virtual box no meu caso. Já o [kubernetes](https://v1-17.docs.kubernetes.io/docs/home/) é um sistema de orquestração de contêineres open-source que automatiza a implantação, o dimensionamento e a gestão de aplicações em contêineres. E os contêineres que serão usado com kubernetes será docker.
<p>
Para gerar um arquivo de provisionamento, o nome desse arquivo deve ser chamado de Vagrantfile, esse arquivo pode ser criado manualmente ou pelo comando: 

```
vagrant init
```
Todas as máquinas provisionadas necessárias, instalação de docker e kubernetes possuem um arquivo pronto para serem utilizados para deixar o passo a passo inda mais fácil de realizado.

## instalação do virtualbox e vagrant
```
sudo apt install virtualbox vagrant -y
```
## Passo a passo com o vagrant
Agora com Vagrant e o virtualbox instalado, podemos começar o provisionamento do nó worker e o nó master, com isso deixei o Vagrantfile de cada um neste repositório.
Para iniciar o provisionamento é só usar o comando:
```
vagrant up
```
e para acessar a máquina instanciada por ssh:
```
vagrant ssh
```
Para destruir a máquina já instanciada, use:
```
vagrant destroy
```
lembrando que esse comando só destruirá a máquina referente ao Vagrantfile da raíz do comando.
Para checar se há alguma máquina rodando pelo vagrant:
```
vagrant global-status
```
## instalação do docker
A instalação do docker é feita através do script criado na raíz do projeto. Executando o script você consegue instalar e colocar o usuário docker no grupo do seu usuário. Com isso não é mais necessário o sudo em comandos docker

```
chmod +x install-docker-ubuntu18.04.sh
```
```
./install-docker-ubuntu18.04.sh
```
## Kubernetes
Para a instalação do kubernetes, também criei um script para facilitar a vida no passo a passo. Os comandos utilizados são os mesmos do script do docker
```
chmod +x install-kubernetes.sh
```
```
./install-kubernetes.sh
```

## Configuração do kubernetes nó master

Após o processo de instalação ser igual para todos os nós, a partir de agora iremos diferenciar o nó master e os wokers. Por isso esses passos deve ocorrer penas no nó master.
<p>
Vamos instalar um "plugin" chamado weave, para a interface de rede dos nós para o cluster, e essa interface deve criada no nó master. Para isso, execute o comando:

```
kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"
```
Após a instalação do weave no nó master você precisa iniciar interface do cluster no nó master, rodando o seguinte comando:
<p> 
Lembre-se de que a rede escolhida é 192.168.0.0 pois é a minha rede local.

 ```
sudo kubeadm init --pod-network-cidr 192.168.0.0/24 --apiserver-advertise-address=192.168.0.36
```
Onde --pod-network-cidr é a rede que será usada no cluster
<p>
Onde --apiserver-advertise-address=192.168.0.36 é o IP do cluster na rede
<p>
Após isso, será gerado um token junto a um comando de join, para os nós workers entrarem na rede do cluster.
<p>
sudo kubeadm join 192.168.0.36:6443 --token ef9quw.bri66uecwcdaywxv --discovery-token-ca-cert-hash sha256:20691412fc34d4effe5dc8c71da336929c91a2d60796ae079d4f63dcd516c2f9


## Configuração do kubernetes nó worker
Para o nó do **meu** worker ingressar no cluseter, o token junto ao comando deve ser executado em cada nó worker. **Lembre-se de que esse token foi gerado para meu cluster da minha rede**
```
sudo kubeadm join 192.168.0.36:6443 --token ef9quw.bri66uecwcdaywxv --discovery-token-ca-cert-hash sha256:20691412fc34d4effe5dc8c71da336929c91a2d60796ae079d4f63dcd516c2f9
```
<p>
Após isso, você pode checar se os nós workers fazem parte do cluster excutando o comando no nó master. Não esqueça que o nome do host dos nós devem ser diferentes, caso contrário ao ingressar no cluster retornará erro:

```
kubectl get nodes
```