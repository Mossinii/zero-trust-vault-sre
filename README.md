# Laboratório de contêineres: Vaultwarden, Nginx Proxy Manager e Portainer

> Protótipo pessoal de estudo. A configuração atual não comprova uma solução Zero Trust, alta disponibilidade ou ambiente pronto para produção.

## Escopo implementado no Compose

O `docker-compose.yml` declara três serviços conectados a uma rede bridge:

- **Nginx Proxy Manager** (`jc21/nginx-proxy-manager`): publica as portas 80, 81 e 443 e mantém dados/certificados nos diretórios `./nginx/data` e `./nginx/letsencrypt`.
- **Vaultwarden** (`vaultwarden/server`): serviço de cofre compatível com o ecossistema Bitwarden, com dados em `./dados-cofre`.
- **Portainer CE** (`portainer/portainer-ce`): painel de administração de contêineres, com dados em `./portainer_data`.

O Compose usa atualmente a tag mutável `latest` para as imagens. Não há no repositório scripts de provisionamento do host, regras UFW, configuração de SSH, Fail2Ban, Traefik, Zabbix ou Grafana. Monitoramento é uma ideia futura, não uma capacidade implementada.

## Cuidados de segurança

- A porta 81 é a interface administrativa do Nginx Proxy Manager e está publicada no host. Restrinja-a a uma rede confiável ou VPN antes de executar o laboratório em uma máquina acessível pela Internet.
- O serviço Portainer monta `/var/run/docker.sock`. Esse socket concede controle administrativo amplo sobre o Docker e os contêineres do host; não exponha uma interface que permita acesso ao Portainer sem controles fortes.
- Use apenas credenciais e dados descartáveis de laboratório. Não armazene segredos reais neste protótipo.
- Antes de qualquer uso fora de um laboratório isolado, fixe versões de imagens testadas, revise portas e controles de acesso e planeje backup/restauração dos diretórios persistentes.

## Limitações

`restart: always` reinicia contêineres, mas não implementa alta disponibilidade. O repositório não inclui configuração de domínio/proxy, validação de certificados, testes, backup, hardening ou evidência de implantação em produção. As afirmações e resultados devem ser atualizados somente quando esses itens forem realmente implementados e testados.
