## Breve introdução
Primeiramente usei o [Vagrant](https://www.vagrantup.com/intro), o Vagrant é um provisionador de máquinas virtuais que utiliza softwares de virtualização, como o virtual box no meu caso. Já o [kubernetes](https://v1-17.docs.kubernetes.io/docs/home/) é um sistema de orquestração de contêineres open-source que automatiza a implantação, o dimensionamento e a gestão de aplicações em contêineres.
<p>
Para gerar um arquivo de provisionamento, o nome desse arquivo deve ser chamado de Vagrantfile, esse arquivo pode ser criado manualmente ou pelo comando: 

```
vagrant init
```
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

## Kubernetes
