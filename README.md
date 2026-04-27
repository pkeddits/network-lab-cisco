# 🌐 Network Lab — Cisco Packet Tracer

> Simulação de rede corporativa com VLANs, roteamento inter-VLAN e ACLs de segurança.

## 📌 Objetivo

Demonstrar conhecimento prático em redes TCP/IP simulando um ambiente corporativo segmentado por departamentos, com controle de acesso entre VLANs.

## 🛠️ Stack

- Cisco Packet Tracer
- Switches gerenciáveis (Catalyst)
- Roteadores Cisco
- Protocolo 802.1Q (VLAN Trunking)

## 🏗️ Topologia

```
Internet
    │
 Roteador
    │
 Switch (Trunk)
 ┌──┴──────┬──────────┐
VLAN 10   VLAN 20   VLAN 30
  TI     Financeiro    RH
```

## ⚙️ O que foi configurado

- [ ] 3 VLANs separadas (TI · Financeiro · RH)
- [ ] Switch com trunk port para o roteador
- [ ] Roteamento inter-VLAN (Router-on-a-stick)
- [ ] DHCP configurado por VLAN
- [ ] ACL bloqueando RH de acessar servidor do Financeiro
- [ ] Testes de conectividade (ping entre VLANs permitidas e bloqueadas)

## 📋 Tabela de Endereçamento

| VLAN | Departamento | Rede | Gateway |
|---|---|---|---|
| 10 | TI | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Financeiro | 192.168.20.0/24 | 192.168.20.1 |
| 30 | RH | 192.168.30.0/24 | 192.168.30.1 |

## 📁 Arquivos

- `topologia.pkt` — arquivo do Packet Tracer para download
- `topologia.png` — diagrama da rede
- `configuracoes/` — configs de cada equipamento

## 📸 Screenshots

> _Em breve_

## 📚 Aprendizados

> _Em breve_

## 🔗 Relacionado

- [linux-server-lab](https://github.com/pkeddits/linux-server-lab)
- [aws-cloud-deploy](https://github.com/pkeddits/aws-cloud-deploy)

---

> 📍 Parte do roadmap de estudos em Cloud · Cybersecurity · Infraestrutura — 2026
