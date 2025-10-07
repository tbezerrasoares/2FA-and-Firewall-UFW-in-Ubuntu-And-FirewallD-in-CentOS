# 2FA e Firewall: UFW no Ubuntu & FirewallD no CentOS

![MCiber Logo](Latex/figs/MCiber-logo.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://shields.io/)
[![Last Updated](https://img.shields.io/badge/last%20update-2025--10--07-blue)](./Latex/main.tex)

## Descrição

Este projeto documenta a configuração de autenticação de dois fatores (2FA) no SSH do Ubuntu, além da implementação e testes de firewalls utilizando UFW (Ubuntu) e FirewallD (CentOS). O relatório completo está disponível em `Latex/main.tex`.

### 📄 [Acesse o PDF do relatório](Latex/main.pdf)

---

## Sumário
- [Introdução](#introdução)
- [Capítulo 1: SSH com 2FA no Ubuntu](#capítulo-1-ssh-com-2fa-no-ubuntu)
- [Capítulo 2: Firewall UFW no Ubuntu](#capítulo-2-firewall-ufw-no-ubuntu)
- [Capítulo 3: FirewallD no CentOS](#capítulo-3-firewalld-no-centos)
- [Conclusão](#conclusão)

---

## Introdução

Este relatório tem como objetivo mostrar como um conjunto de ferramentas pode ser utilizado para garantir autenticação de dois fatores e criar/testar firewalls em ambientes Ubuntu e CentOS.

---

## Capítulo 1: SSH com 2FA no Ubuntu

### Instalação e configuração dos pacotes necessários

Após instalar o Ubuntu, inicie uma sessão no terminal e instale o módulo PAM do Google Authenticator:

```bash
sudo apt install libpam-google-authenticator
```

Edite o arquivo `/etc/pam.d/sshd` e adicione a linha de configuração conforme indicado. Reinicie o serviço SSH:

```bash
sudo systemctl restart sshd.service
```

Altere as configurações em `/etc/ssh/sshd_config`, mudando `ChallengeResponseAuthentication` para `yes` e descomentando `PasswordAuthentication yes`.

![Google Authenticator PAM module](Latex/figs/Part%201/ssh_1.png)

### Configurando a autenticação

Instale o app Google Authenticator no celular. No terminal, execute:

```bash
google-authenticator
```

Siga as instruções para configurar o app, escaneando o QR code ou inserindo a chave manualmente.

![Google Authenticator App](Latex/figs/Part%201/ssh_18.png)

### Testando a autenticação

Instale o telnetd para testes:

```bash
sudo apt install telnetd
```

Descubra o IP da máquina e tente conectar via SSH de outro terminal. Se necessário, adicione uma regra no firewall para liberar o acesso SSH.

![SSH connection usando 2FA](Latex/figs/Part%201/ssh_16.png)

---

## Capítulo 2: Firewall UFW no Ubuntu

Este capítulo demonstra o uso do UFW em um ambiente Ubuntu com três máquinas: VM1 (Cliente), VM2 (Servidor) e VM3 (Proxy).

### Passo 1: Instalar serviços necessários

- Instale telnet nas VMs:
  ```bash
  sudo apt install telnetd
  ```
- Conecte as VMs via SSH e habilite o UFW:
  ```bash
  sudo ufw enable
  ```
- Altere a política padrão em `/etc/default/ufw` para ACCEPT e resete o firewall:
  ```bash
  sudo ufw reset
  ```
- Instale o Apache no servidor e permita o serviço no firewall:
  ```bash
  sudo apt install apache2
  sudo ufw allow 'Apache'
  ```

![Instalação do Apache](Latex/figs/Part%202/Step%201/b-1%20install%20apache.png)

### Passo 2: Configurando o Firewall

- Bloqueie a porta 23 (telnet):
  ```bash
  sudo ufw deny 23
  ```
- Teste as regras tentando conexões entre as VMs.
- Instale o navegador Lynx e teste o acesso HTTP:
  ```bash
  sudo apt install lynx
  ```
- Bloqueie a porta 80 para impedir acesso HTTP:
  ```bash
  sudo ufw deny 80
  ```

![Bloqueio de Telnet](Latex/figs/Part%202/Step%202/a-blocking%20telnet%20vm1.png)

### Passo 3: Evadindo o Egress Filtering

- Crie um túnel SSH entre as VMs para burlar as regras do firewall:
  ```bash
  ssh -L 8000:vm2:23 user@vm3
  telnet localhost 8000
  ```

![SSH Tunnel](Latex/figs/Part%202/Step%203/a-1%20SSH%20Tunnel%20VM1%20to%20VM3.png)

---

## Capítulo 3: FirewallD no CentOS

Este capítulo mostra a configuração do FirewallD em um ambiente CentOS, abordando diferentes cenários de acesso ao serviço httpd.

### Instalação dos serviços

- Atualize o repositório e instale o httpd:
  ```bash
  sudo yum update httpd
  sudo yum install httpd
  ```
- Crie o arquivo `index.html` e teste o serviço.

![Instalação do httpd](Latex/figs/Part%203/1-b%20-%20Install%20httpd.png)

### Cenários de configuração

1. **Tudo tem acesso ao httpd**
2. **Negar acesso a tudo**
3. **Permitir acesso ao httpd em ambas interfaces**
4. **Permitir acesso apenas de máquinas locais**
5. **Permitir acesso apenas à Box1 na zona interna**
6. **Configurar o webserver como gateway para a LAN**

Cada cenário é ilustrado com imagens do ambiente e comandos utilizados.

---

## Conclusão

O relatório demonstra como configurar autenticação de dois fatores e firewalls em ambientes Linux, explorando tanto UFW quanto FirewallD, além de técnicas para testar e contornar regras de firewall.

---

## Créditos
- Sara Pinheiro, n.º 27806
- Tibério Soares, n.º 29311

Supervisor: Prof. Silvestre Malta

> Relatório acadêmico sobre autenticação de dois fatores e configuração de firewalls em ambientes Linux.
