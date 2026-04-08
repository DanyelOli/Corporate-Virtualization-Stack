![Proxmox](https://img.shields.io/badge/Proxmox-VE-orange?style=for-the-badge&logo=proxmox&logoColor=white)
![pfSense](https://img.shields.io/badge/pfSense-Firewall-red?style=for-the-badge&logo=pfsense&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Container-blue?style=for-the-badge&logo=docker&logoColor=white)

# 🏗️ Infraestrutura Corporativa com Proxmox VE

## 📌 Visão Geral
Implementação e administração de infraestrutura corporativa baseada em virtualização com Proxmox, contemplando múltiplos hosts, backup dedicado, segmentação de rede, VPN entre unidades e serviços críticos de negócio.

Ambiente projetado com foco em disponibilidade, organização, segurança e escalabilidade.

---

## 🧱 Arquitetura

- 2 hosts de virtualização com Proxmox VE
- 1 servidor dedicado de backup com Proxmox Backup Server (PBS)
- Firewall centralizado com pfSense
- Segmentação de rede via VLANs
- Integração entre matriz e filial via VPN IPsec
- Acesso remoto seguro via OpenVPN
- Ambiente híbrido (Windows + Linux + Containers)

---

## 🔧 Virtualização

### 🔹 Host: Master_01
- CPU: Intel Xeon Silver 4110 (16 vCPUs)
- RAM: 62 GB
- Storage: 1.28 TB

#### VMs:
- VM-100  
  - Oracle Linux  
  - Banco de dados

- VM-101  
  - Windows Server 2019  
  - Aplicações: DocFiscal, WTA, UniFi Controller

---

### 🔹 Host: Master_02
- CPU: Intel Xeon E5-2407 v2
- RAM: 70 GB
- Storage: 3.57 TB

#### VMs:
- SRV-02-CEM  
  - Windows Server 2012  
  - Sistemas: Fusion e CEM

- SERVER-2019  
  - Windows Server 2019  
  - Active Directory + File Server

- VM-PORTO  
  - Debian 12  
  - Docker (Painel de clientes)

- VM-DOCKER  
  - Debian 12  
  - Docker (GLPI, N8N, Inventário)

---

## 💾 Backup

- Solução: Proxmox Backup Server (PBS)
- Servidor dedicado: Sim
- Tipo: Snapshot automatizado
- Frequência:
  - Diária: Banco de dados, Active Directory e File Server
  - Semanal/Mensal: demais VMs
- Retenção: 1 a 2 versões
- Destino: Local (rede interna)
- Replicação externa: Não

---

## 🌐 Rede e Segurança

- Firewall central: pfSense
- Links de internet:
  - Primário: Giga+
  - Secundário: BrisaNet
- Failover: Ativo

- Switch gerenciável: Intelbras S2050G+

### VLANs:
- VLAN 1 – Default
- VLAN 2 – Wi-Fi
- VLAN 3 – RF

### Arquitetura de Rede:
- Roteamento centralizado no firewall
- Inter-VLAN routing controlado via pfSense
- Segmentação por tipo de uso
- Isolamento de rede de visitantes

---

## 📶 Wi-Fi

- Controladora: UniFi Controller

### Redes:
- Wi-Fi Administrativo:
  - Master_Administrativo
  - Master_Adm_Eusebio

- Wi-Fi Visitantes:
  - ParceiroMaster
  - Parceiro_Eusebio

- Segmentação via VLAN

---

## 🔐 Conectividade e VPN

### 🔹 VPN Site-to-Site
- Tecnologia: IPsec
- Topologia:
  - Matriz ↔ Filial (Eusébio)
- Função:
  - Integração de redes
  - Acesso a recursos internos entre unidades
  - Comunicação segura entre ambientes

### 🔹 VPN de Acesso Remoto
- Tecnologia: OpenVPN
- Uso:
  - Acesso remoto seguro para usuários específicos
- Controle:
  - Autenticação e restrição por perfil

---

## 👥 Gestão de Usuários e Acessos

- Active Directory implementado
- Ambiente com aproximadamente 50 usuários
- Autenticação centralizada
- File Server com compartilhamento de rede
- Mapeamento de unidades de rede
- Controle de permissões baseado em grupos (nível básico)

### Controle de Acesso:
- Separação por setores
- Gerenciamento via grupos do AD
- Restrição de acesso a diretórios

---

## 🐳 Containers e Serviços

Ambiente com uso de Docker para serviços internos:

- GLPI (gestão de chamados e inventário)
- N8N (automação de processos)
- Painel de clientes (web)
- Inventário automatizado

---

## ⚙️ Destaques Técnicos

- Ambiente virtualizado com múltiplos hosts
- Separação de workloads por função
- Backup automatizado com PBS
- Failover de internet configurado
- VPN site-to-site entre matriz e filial
- VPN para acesso remoto seguro
- Segmentação de rede com VLANs
- Infraestrutura híbrida (Windows + Linux)
- Deploy de aplicações via containers
- Controle centralizado de usuários

---

## 🧠 Tecnologias Utilizadas

- Proxmox VE
- Proxmox Backup Server
- pfSense
- Docker
- Windows Server (2012 / 2019)
- Debian Linux
- Oracle Linux
- UniFi Controller

---

Implementação completa de infraestrutura de TI para ambiente de médio porte (~50 usuários), integrando matriz e filial com foco em alta disponibilidade e segurança.

![Topologia da Rede](./assets/network-topology.png)

## 🎯 Escopo do Projeto

### 💻 Virtualização e Alta Disponibilidade
* **Hosts Proxmox VE:** Gerenciamento de servidores Master_01 e Master_02.
* **Workloads Híbridos:** Mix de instâncias Windows Server 2019 (AD/File Server) e Linux Debian/Oracle.
* **Segurança de Dados:** Proxmox Backup Server (PBS) dedicado com snapshots automatizados para recuperação de desastres.

### 🛡️ Segurança de Rede (pfSense)
* **Alta Disponibilidade de Link:** Multi-WAN com Failover ativo entre operadoras Giga+ e BrisaNet.
* **Segmentação Lógica:** VLANs para isolamento de tráfego (Administrativo, Wi-Fi, Visitantes).
* **Conectividade Segura:** VPN Site-to-Site (IPsec) entre Matriz e Filial (Eusébio) + OpenVPN para usuários remotos.

### 🐳 Serviços e Automação (Docker)
* **Gestão e Inventário:** GLPI para controle de ativos e chamados.
* **Automação:** Workflows em n8n para integração de processos.
* **Aplicações:** Painel de clientes e monitoramento centralizado.

## 🚀 Tecnologias Aplicadas
* **Virtualização:** Proxmox VE, PBS.
* **Firewall/Routing:** pfSense, Intelbras Layer 3.
* **Sistemas:** Windows Server (2012/2019), Debian 12, Oracle Linux.
* **Wi-Fi:** UniFi Controller.
* **Automação:** Docker, n8n.

---
*Este repositório serve como portfólio técnico para demonstração de competências em administração de sistemas e infraestrutura de redes.*

## 📊 Considerações Finais

Este projeto representa a implementação completa de uma infraestrutura corporativa funcional, incluindo virtualização, segurança de rede, backup e serviços críticos, com foco em disponibilidade, organização e escalabilidade.

A arquitetura foi projetada para atender múltiplos usuários e unidades, garantindo conectividade segura, gerenciamento centralizado e continuidade operacional.