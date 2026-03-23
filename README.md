## Zero-Trust Vault: Gestor de Credenciais Corporativo (SRE / DevOps)

## O Problema
Pequenas e médias empresas frequentemente gerenciam senhas críticas e acessos de infraestrutura em planilhas ou comunicadores não criptografados. Essa prática gera um alto risco de vazamento de dados, movimentação lateral em caso de invasões e quebra de conformidade com normas de segurança.

## A Solução
Provisionamento automatizado de um Cofre de Senhas Zero-Trust (Vaultwarden) em ambiente On-Premise/Cloud. A infraestrutura é protegida por um Proxy Reverso (Traefik) atuando como gateway único, garantindo roteamento dinâmico, renovação automática de certificados SSL/TLS e isolamento total via arquitetura conteinerizada.

## Stack Tecnológica (IaC & Containers)
* **Sistema Operacional:** Linux (Ubuntu/CentOS)
* **Orquestração:** Docker & Docker Compose
* **Proxy & SSL:** Traefik (Roteamento dinâmico e Let's Encrypt)
* **Aplicação:** Vaultwarden (Bitwarden Server em Rust)
* **Segurança:** Hardening via Bash Script (UFW, SSH Keys, Fail2Ban)

## Arquitetura SRE & Operações
1. **Infraestrutura como Código (IaC):** Deploy automatizado, padronizado e auditável.
2. **Alta Disponibilidade e Resiliência:** Containers isolados com políticas de auto-recuperação (`restart: always`).
3. **Observabilidade (Roadmap):** Integração futura com Zabbix e Grafana para monitoramento proativo de uptime, latência e consumo de recursos (CPU/RAM).
