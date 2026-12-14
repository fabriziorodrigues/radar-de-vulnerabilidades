# Radar das Vulnerabilidades — 14/12/2026

**Janela:** 13/12 às 05h → 14/12 às 05h (Campo Grande/MS, UTC−04:00). **Gerado:** 14/12/2026 às 05:12.

**177 fichas verificadas, incluindo 5 revisões de registros anteriores.** Em destaque: ImageMagick (CVSS 8,7, VulnCheck CNA), por risco de travamento no processamento FITS. Se seu serviço aceita esse formato de terceiros, confira onde o conversor roda e a correção do seu ramo. Totais do NVD e novas inclusões no KEV não foram confirmados para a janela.

[Acesse o JSON da edição](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-14-radar-de-vulnerabilidades.json) · [Contrato de dados v1](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/schema/v1.json)

## O que conferir primeiro


### Dropbear SSH — CVE-2026-151151
**Severidade:** 7,5 (4.0) · Alto · VulnCheck CNA.
**Impacto:** Permissões excessivas podem ser aplicadas a arquivos recebidos via SCP integrado.
**Escopo:** Aplica-se ao fluxo de recepção por SCP do Dropbear; verifique o firmware ou pacote realmente em uso.
**Correção:** 2026.95.

- Atualize para a correção do upstream ou do fornecedor e revise as permissões dos arquivos recebidos no fluxo afetado.

Fontes: [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-151151) · [CVE Program — espelho oficial](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/151xxx/CVE-2026-151151.json) · [Projeto Dropbear](https://github.com/mkj/dropbear/releases/tag/DROPBEAR_2026.95).

### Vim — CVE-2026-151185
**Severidade:** 8,4 (4.0) · Alto · VulnCheck CNA.
**Impacto:** Risco de execução indevida de código no recurso de ajuda do plug-in PowerShell do Vim.
**Escopo:** O escopo é a ajuda do plug-in no Vim, não uma falha no PowerShell nem toda abertura de arquivo.
**Correção:** 9.2.1346.

- Aplique o patch 9.2.1346 ou correção equivalente do mantenedor da distribuição. Até corrigir, evite a ajuda do plug-in com entradas não confiáveis.

Fontes: [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-151185) · [CVE Program — espelho oficial](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/151xxx/CVE-2026-151185.json) · [Projeto Vim](https://github.com/vim/vim/releases/tag/v9.2.1346).

### ImageMagick — CVE-2026-151153
**Severidade:** 8,7 (4.0) · Alto · VulnCheck CNA.
**Impacto:** O processamento FITS pode prender o decodificador e consumir CPU, comprometendo a disponibilidade da conversão.
**Escopo:** A condição requer que a entrada alcance o decodificador FITS. Priorize serviços que recebem esse formato de terceiros; a CVE não indica, por si só, vazamento.
**Correção:** 6.9.13-63 (linha 6); 7.1.2-38 (linha 7).

- Confirme a versão realmente usada pelo processo, contêiner ou servidor e aplique a atualização do seu ramo.
- Se o serviço não precisa de FITS, avalie desabilitar o formato na política de segurança após testar. Limites de CPU e de tempo reduzem o impacto, mas não substituem atualizar.

Fontes: [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-151153) · [CVE Program — espelho oficial](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/151xxx/CVE-2026-151153.json) · [Projeto ImageMagick](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-38) · [Projeto ImageMagick](https://github.com/ImageMagick/ImageMagick6/releases/tag/6.9.13-63).

### ExifTool / Image::ExifTool — CVE-2026-151084
**Severidade:** Sem nota no registro consultado.
**Impacto:** Em fluxos específicos de cópia de metadados, entradas não confiáveis podem levar à execução indevida de código com as permissões do processo.
**Escopo:** O escopo é o tratamento estruturado de metadados indicado pelo CNA, não toda leitura simples. O CNA não publicou CVSS no registro consultado.
**Correção:** 13.68.

- Atualize a cópia usada nos scripts ou contêineres. Até corrigir, não copie metadados estruturados de arquivos não confiáveis e isole o processamento.

Fontes: [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-151084) · [CVE Program — espelho oficial](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/151xxx/CVE-2026-151084.json) · [Projeto ExifTool](https://security-tracker.debian.org/tracker/CVE-2026-151084).

## Revisões, sem repetir uma CVE como novidade

- [CVE-2026-127925](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/127xxx/CVE-2026-127925.json) · Advanced Cluster Security for Kubernetes: A matriz passou a separar os ramos 4.10, 4.11 e 5.0.
- [CVE-2026-95519](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/95xxx/CVE-2026-95519.json) · RHEL 7 ELS / Samba: CVE anterior; o ramo RHEL 7 ELS e o pacote não afetado agora constam em separado.
- [CVE-2026-95521](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/95xxx/CVE-2026-95521.json) · RHEL 7 ELS / Samba: CVE anterior; o ramo RHEL 7 ELS e o pacote não afetado agora constam em separado.
- [CVE-2026-138253](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/138xxx/CVE-2026-138253.json) · Extensão Form log: O intervalo único até antes de 2.6.3 foi substituído por dois intervalos distintos.
- [CVE-2026-121844](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/121xxx/CVE-2026-121844.json) · Produtos Red Hat: Na matriz do CNA, Exploit Intelligence passou de afetado a não afetado. Isso não se estende a todos os outros produtos.

## Inventário defensivo

| CVE | Componente | CVSS / versão | Correção verificada ou próxima ação |
| :-- | :-- | :-- | :-- |
| [CVE-2026-150795](https://www.cve.org/CVERecord?id=CVE-2026-150795) | A950RG | 10 (4.0) · Crítico | Confirmar com o mantenedor |
| [CVE-2026-150737](https://www.cve.org/CVERecord?id=CVE-2026-150737) | AC8 | 9,4 (4.0) · Crítico | Confirmar com o mantenedor |
| [CVE-2026-150724](https://www.cve.org/CVERecord?id=CVE-2026-150724) | E15 | 9,4 (4.0) · Crítico | Confirmar com o mantenedor |
| [CVE-2026-150804](https://www.cve.org/CVERecord?id=CVE-2026-150804) | gsd-core | 9,4 (4.0) · Crítico | Confirmar com o mantenedor |
| [CVE-2026-151073](https://www.cve.org/CVERecord?id=CVE-2026-151073) | DIR-820LW | 9,3 (4.0) · Crítico | Confirmar com o mantenedor |
| [CVE-2026-151154](https://www.cve.org/CVERecord?id=CVE-2026-151154) | fusionpbx | 9,3 (4.0) · Crítico | Confirmar com o mantenedor |
| [CVE-2026-151155](https://www.cve.org/CVERecord?id=CVE-2026-151155) | SBN-Client | 9,2 (4.0) · Crítico | Confirmar com o mantenedor |
| [CVE-2026-151064](https://www.cve.org/CVERecord?id=CVE-2026-151064) | question2answer | 9,1 (4.0) · Crítico | Confirmar com o mantenedor |
| [CVE-2026-151181](https://www.cve.org/CVERecord?id=CVE-2026-151181) | YurunHttp | 9,1 (4.0) · Crítico | Confirmar com o mantenedor |
| [CVE-2026-151184](https://www.cve.org/CVERecord?id=CVE-2026-151184) | YurunHttp | 9,1 (4.0) · Crítico | Confirmar com o mantenedor |
| [CVE-2026-151153](https://www.cve.org/CVERecord?id=CVE-2026-151153) | ImageMagick | 8,7 (4.0) · Alto | 6.9.13-63 (linha 6); 7.1.2-38 (linha 7) |
| [CVE-2026-151185](https://www.cve.org/CVERecord?id=CVE-2026-151185) | Vim | 8,4 (4.0) · Alto | 9.2.1346 |
| [CVE-2026-151084](https://www.cve.org/CVERecord?id=CVE-2026-151084) | ExifTool / Image::ExifTool | Sem nota no registro consultado | 13.68 |
| [CVE-2026-127925](https://www.cve.org/CVERecord?id=CVE-2026-127925) | Advanced Cluster Security for Kubernetes | 9,9 (3.1) · Crítico | Conferir RHSA do ramo |
| [CVE-2026-151066](https://www.cve.org/CVERecord?id=CVE-2026-151066) | DIR-820L | 8,8 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-148803](https://www.cve.org/CVERecord?id=CVE-2026-148803) | Hippoo Mobile App for WooCommerce | 8,8 (3.1) · Alto | 1.13.3 |
| [CVE-2026-148799](https://www.cve.org/CVERecord?id=CVE-2026-148799) | King Addons for Elementor | 8,8 (3.1) · Alto | 51.1.91 |
| [CVE-2026-148796](https://www.cve.org/CVERecord?id=CVE-2026-148796) | Secure MCP Server for Claude, ChatGPT, Gemini and other AI Agents | 8,8 (3.1) · Alto | 1.5.13 |
| [CVE-2026-148743](https://www.cve.org/CVERecord?id=CVE-2026-148743) | TrackShip for WooCommerce | 8,8 (3.1) · Alto | 2.1.0 |
| [CVE-2026-148797](https://www.cve.org/CVERecord?id=CVE-2026-148797) | TrackShip for WooCommerce | 8,8 (3.1) · Alto | 2.1.1 |
| [CVE-2026-148795](https://www.cve.org/CVERecord?id=CVE-2026-148795) | Uncanny Automator | 8,8 (3.1) · Alto | 8.2.0 |
| [CVE-2026-150725](https://www.cve.org/CVERecord?id=CVE-2026-150725) | E15 | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151197](https://www.cve.org/CVERecord?id=CVE-2026-151197) | Electronic Document and Records Management System | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151174](https://www.cve.org/CVERecord?id=CVE-2026-151174) | fontkit | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151175](https://www.cve.org/CVERecord?id=CVE-2026-151175) | fontkit | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151176](https://www.cve.org/CVERecord?id=CVE-2026-151176) | fontkit | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151096](https://www.cve.org/CVERecord?id=CVE-2026-151096) | MagnusBilling | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151097](https://www.cve.org/CVERecord?id=CVE-2026-151097) | MagnusBilling | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-150796](https://www.cve.org/CVERecord?id=CVE-2026-150796) | nfdump | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151067](https://www.cve.org/CVERecord?id=CVE-2026-151067) | pypiserver | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151063](https://www.cve.org/CVERecord?id=CVE-2026-151063) | sdnext | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151059](https://www.cve.org/CVERecord?id=CVE-2026-151059) | siyuan | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151180](https://www.cve.org/CVERecord?id=CVE-2026-151180) | YurunHttp | 8,7 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151061](https://www.cve.org/CVERecord?id=CVE-2026-151061) | openidea | 8,5 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-150717](https://www.cve.org/CVERecord?id=CVE-2026-150717) | PureVPN | 8,5 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151179](https://www.cve.org/CVERecord?id=CVE-2026-151179) | YurunHttp | 8,3 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151068](https://www.cve.org/CVERecord?id=CVE-2026-151068) | celery | 8,2 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-114465](https://www.cve.org/CVERecord?id=CVE-2026-114465) | Crafty Controller | 8,2 (3.1) · Alto | Confirmar com o mantenedor |
| [CVE-2026-126603](https://www.cve.org/CVERecord?id=CVE-2026-126603) | Crafty Controller | 8,2 (3.1) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151178](https://www.cve.org/CVERecord?id=CVE-2026-151178) | YurunHttp | 8,2 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-95519](https://www.cve.org/CVERecord?id=CVE-2026-95519) | RHEL 7 ELS / Samba | 7,8 (3.1) · Alto | Samba 0:4.11.3-48.el7_9.3 no RHEL 7 ELS (matriz CNA) |
| [CVE-2026-95521](https://www.cve.org/CVERecord?id=CVE-2026-95521) | RHEL 7 ELS / Samba | 7,8 (3.1) · Alto | Samba 0:4.11.3-48.el7_9.3 no RHEL 7 ELS (matriz CNA) |
| [CVE-2026-112367](https://www.cve.org/CVERecord?id=CVE-2026-112367) | Crafty Controller | 7,6 (3.1) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151062](https://www.cve.org/CVERecord?id=CVE-2026-151062) | Warpgate | 7,6 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151151](https://www.cve.org/CVERecord?id=CVE-2026-151151) | Dropbear SSH | 7,5 (4.0) · Alto | 2026.95 |
| [CVE-2026-145195](https://www.cve.org/CVERecord?id=CVE-2026-145195) | Red Hat Enterprise Linux 10; Red Hat Enterprise Linux 8; Red Hat Enterprise Linux 9 | 7,5 (3.1) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151060](https://www.cve.org/CVERecord?id=CVE-2026-151060) | higress | 7,2 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-148781](https://www.cve.org/CVERecord?id=CVE-2026-148781) | Ads by WPQuads | 7,1 (3.1) · Alto | 3.0.7 |
| [CVE-2026-141003](https://www.cve.org/CVERecord?id=CVE-2026-141003) | Branda | 7,1 (3.1) · Alto | 3.4.34 |
| [CVE-2026-148775](https://www.cve.org/CVERecord?id=CVE-2026-148775) | Custom Price Labels for WooCommerce | 7,1 (3.1) · Alto | 2.5.16 |
| [CVE-2026-144105](https://www.cve.org/CVERecord?id=CVE-2026-144105) | JS Help Desk | 7,1 (3.1) · Alto | 5.1.1 |
| [CVE-2026-148777](https://www.cve.org/CVERecord?id=CVE-2026-148777) | King Addons for Elementor | 7,1 (3.1) · Alto | 51.1.91 |
| [CVE-2026-151186](https://www.cve.org/CVERecord?id=CVE-2026-151186) | mcp-memory-service | 7,1 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151147](https://www.cve.org/CVERecord?id=CVE-2026-151147) | pangolin | 7,1 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-151152](https://www.cve.org/CVERecord?id=CVE-2026-151152) | pypiserver | 7,1 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-148787](https://www.cve.org/CVERecord?id=CVE-2026-148787) | Realtyna Organic IDX plugin | 7,1 (3.1) · Alto | 5.6.2 |
| [CVE-2026-150723](https://www.cve.org/CVERecord?id=CVE-2026-150723) | Sovereign OS | 7,1 (4.0) · Alto | Confirmar com o mantenedor |
| [CVE-2026-136086](https://www.cve.org/CVERecord?id=CVE-2026-136086) | WpEvently | 7,1 (3.1) · Alto | 5.7.18 |
| [CVE-2026-150807](https://www.cve.org/CVERecord?id=CVE-2026-150807) | any-auto-register | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150701](https://www.cve.org/CVERecord?id=CVE-2026-150701) | Bill Payment Reminder | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150720](https://www.cve.org/CVERecord?id=CVE-2026-150720) | bluebubbles-server | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150721](https://www.cve.org/CVERecord?id=CVE-2026-150721) | bluebubbles-server | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150781](https://www.cve.org/CVERecord?id=CVE-2026-150781) | College-management-system | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150787](https://www.cve.org/CVERecord?id=CVE-2026-150787) | Computer Repair Shop Management System | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150767](https://www.cve.org/CVERecord?id=CVE-2026-150767) | ConvertX | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150794](https://www.cve.org/CVERecord?id=CVE-2026-150794) | DIR-X1860 | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150802](https://www.cve.org/CVERecord?id=CVE-2026-150802) | dolt | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150770](https://www.cve.org/CVERecord?id=CVE-2026-150770) | ekko-studio | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150812](https://www.cve.org/CVERecord?id=CVE-2026-150812) | fastapi-langgraph-agent-production-ready-template | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150809](https://www.cve.org/CVERecord?id=CVE-2026-150809) | fastapi-react | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150719](https://www.cve.org/CVERecord?id=CVE-2026-150719) | fideo-live-record | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150793](https://www.cve.org/CVERecord?id=CVE-2026-150793) | FileManager | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150786](https://www.cve.org/CVERecord?id=CVE-2026-150786) | gin-admin | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150811](https://www.cve.org/CVERecord?id=CVE-2026-150811) | gin-web | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150806](https://www.cve.org/CVERecord?id=CVE-2026-150806) | go-gin-example | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150813](https://www.cve.org/CVERecord?id=CVE-2026-150813) | GrowChief | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150636](https://www.cve.org/CVERecord?id=CVE-2026-150636) | IntellectKindergarten_Managamenet_System | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-142370](https://www.cve.org/CVERecord?id=CVE-2026-142370) | kessainavi EC-CUBE kessai module | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150780](https://www.cve.org/CVERecord?id=CVE-2026-150780) | kroki | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150702](https://www.cve.org/CVERecord?id=CVE-2026-150702) | LANserve | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150746](https://www.cve.org/CVERecord?id=CVE-2026-150746) | Laundry Management System | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150783](https://www.cve.org/CVERecord?id=CVE-2026-150783) | Laundry Management System | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150784](https://www.cve.org/CVERecord?id=CVE-2026-150784) | Laundry Management System | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150792](https://www.cve.org/CVERecord?id=CVE-2026-150792) | library_manager_system | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150709](https://www.cve.org/CVERecord?id=CVE-2026-150709) | MacCMS10 | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150741](https://www.cve.org/CVERecord?id=CVE-2026-150741) | mcp-tinybird | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150769](https://www.cve.org/CVERecord?id=CVE-2026-150769) | MCPHub | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150805](https://www.cve.org/CVERecord?id=CVE-2026-150805) | mean | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150810](https://www.cve.org/CVERecord?id=CVE-2026-150810) | NBlog | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150789](https://www.cve.org/CVERecord?id=CVE-2026-150789) | odata-sequelize | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150773](https://www.cve.org/CVERecord?id=CVE-2026-150773) | open-connector | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150774](https://www.cve.org/CVERecord?id=CVE-2026-150774) | open-wearables | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150771](https://www.cve.org/CVERecord?id=CVE-2026-150771) | OpenBiliClaw | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150772](https://www.cve.org/CVERecord?id=CVE-2026-150772) | OpenBiliClaw | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150779](https://www.cve.org/CVERecord?id=CVE-2026-150779) | openGraphScraper | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150808](https://www.cve.org/CVERecord?id=CVE-2026-150808) | ownphotos | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-151149](https://www.cve.org/CVERecord?id=CVE-2026-151149) | pickledb | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150734](https://www.cve.org/CVERecord?id=CVE-2026-150734) | pinpoint | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150735](https://www.cve.org/CVERecord?id=CVE-2026-150735) | pinpoint | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150788](https://www.cve.org/CVERecord?id=CVE-2026-150788) | Product Expiry Monitoring System | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150708](https://www.cve.org/CVERecord?id=CVE-2026-150708) | recorder | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-151177](https://www.cve.org/CVERecord?id=CVE-2026-151177) | s-ui | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-151051](https://www.cve.org/CVERecord?id=CVE-2026-151051) | system | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-151065](https://www.cve.org/CVERecord?id=CVE-2026-151065) | tg2 | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150755](https://www.cve.org/CVERecord?id=CVE-2026-150755) | UERANSIM | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150637](https://www.cve.org/CVERecord?id=CVE-2026-150637) | User Management System | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150790](https://www.cve.org/CVERecord?id=CVE-2026-150790) | validator.js | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150745](https://www.cve.org/CVERecord?id=CVE-2026-150745) | webchat | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150756](https://www.cve.org/CVERecord?id=CVE-2026-150756) | whisper.cpp | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-151182](https://www.cve.org/CVERecord?id=CVE-2026-151182) | YurunHttp | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-151183](https://www.cve.org/CVERecord?id=CVE-2026-151183) | YurunHttp | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150768](https://www.cve.org/CVERecord?id=CVE-2026-150768) | Zilla | 6,9 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-148782](https://www.cve.org/CVERecord?id=CVE-2026-148782) | Dokan | 6,5 (3.1) · Médio | 5.3.9 |
| [CVE-2026-148778](https://www.cve.org/CVERecord?id=CVE-2026-148778) | King Addons for Elementor | 6,5 (3.1) · Médio | 51.1.91 |
| [CVE-2026-148800](https://www.cve.org/CVERecord?id=CVE-2026-148800) | Realtyna Organic IDX plugin | 6,5 (3.1) · Médio | 5.6.2 |
| [CVE-2026-144502](https://www.cve.org/CVERecord?id=CVE-2026-144502) | S2OPC | 6,5 (3.1) · Médio | Confirmar com o mantenedor |
| [CVE-2026-126600](https://www.cve.org/CVERecord?id=CVE-2026-126600) | Crafty Controller | 6,3 (3.1) · Médio | Confirmar com o mantenedor |
| [CVE-2026-133573](https://www.cve.org/CVERecord?id=CVE-2026-133573) | kessainavi EC-CUBE kessai module | 6,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-130448](https://www.cve.org/CVERecord?id=CVE-2026-130448) | Wireshark | 5,5 (3.1) · Médio | Confirmar com o mantenedor |
| [CVE-2026-133623](https://www.cve.org/CVERecord?id=CVE-2026-133623) | Wireshark | 5,5 (3.1) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150803](https://www.cve.org/CVERecord?id=CVE-2026-150803) | agent-orchestrator | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150757](https://www.cve.org/CVERecord?id=CVE-2026-150757) | Auto Upload Images | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-141185](https://www.cve.org/CVERecord?id=CVE-2026-141185) | Blackboard Learn (Ultra) | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-141186](https://www.cve.org/CVERecord?id=CVE-2026-141186) | Blackboard Learn (Ultra) | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-126602](https://www.cve.org/CVERecord?id=CVE-2026-126602) | Crafty Controller | 5,3 (3.1) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150751](https://www.cve.org/CVERecord?id=CVE-2026-150751) | CubeRoot | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-151148](https://www.cve.org/CVERecord?id=CVE-2026-151148) | drydock | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-138253](https://www.cve.org/CVERecord?id=CVE-2026-138253) | Extensão Form log | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-144686](https://www.cve.org/CVERecord?id=CVE-2026-144686) | GROWI | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150748](https://www.cve.org/CVERecord?id=CVE-2026-150748) | library_manager_system | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150749](https://www.cve.org/CVERecord?id=CVE-2026-150749) | library_manager_system | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150750](https://www.cve.org/CVERecord?id=CVE-2026-150750) | library_manager_system | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150791](https://www.cve.org/CVERecord?id=CVE-2026-150791) | library_manager_system | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150694](https://www.cve.org/CVERecord?id=CVE-2026-150694) | LibRaw | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150718](https://www.cve.org/CVERecord?id=CVE-2026-150718) | LibRaw | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150743](https://www.cve.org/CVERecord?id=CVE-2026-150743) | MuJS | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-151173](https://www.cve.org/CVERecord?id=CVE-2026-151173) | pdfkit | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150736](https://www.cve.org/CVERecord?id=CVE-2026-150736) | pinpoint | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150747](https://www.cve.org/CVERecord?id=CVE-2026-150747) | pyrogram | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150700](https://www.cve.org/CVERecord?id=CVE-2026-150700) | Real Estate Property Listing App | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150778](https://www.cve.org/CVERecord?id=CVE-2026-150778) | reticle | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150693](https://www.cve.org/CVERecord?id=CVE-2026-150693) | RuoYi-Cloud | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150692](https://www.cve.org/CVERecord?id=CVE-2026-150692) | RuoYi-Vue | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150696](https://www.cve.org/CVERecord?id=CVE-2026-150696) | Secured E-Voting System | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150699](https://www.cve.org/CVERecord?id=CVE-2026-150699) | Secured E-Voting System | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150742](https://www.cve.org/CVERecord?id=CVE-2026-150742) | Shinobi | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150722](https://www.cve.org/CVERecord?id=CVE-2026-150722) | Sovereign OS | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150777](https://www.cve.org/CVERecord?id=CVE-2026-150777) | tick-stock-panel | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150782](https://www.cve.org/CVERecord?id=CVE-2026-150782) | vobject | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150698](https://www.cve.org/CVERecord?id=CVE-2026-150698) | Website Link Extractor | 5,3 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150697](https://www.cve.org/CVERecord?id=CVE-2026-150697) | Barangay Resident Profiling and Information Management System | 5,1 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150754](https://www.cve.org/CVERecord?id=CVE-2026-150754) | cfiles | 5,1 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150744](https://www.cve.org/CVERecord?id=CVE-2026-150744) | class.upload.php | 5,1 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-151199](https://www.cve.org/CVERecord?id=CVE-2026-151199) | MGH-700; MGH-710; MGH-900 | 5,1 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-151052](https://www.cve.org/CVERecord?id=CVE-2026-151052) | phpMyAdmin | 5,1 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-151150](https://www.cve.org/CVERecord?id=CVE-2026-151150) | twenty | 5,1 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150753](https://www.cve.org/CVERecord?id=CVE-2026-150753) | UReport | 5,1 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150695](https://www.cve.org/CVERecord?id=CVE-2026-150695) | squashfs-tools | 4,8 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-150710](https://www.cve.org/CVERecord?id=CVE-2026-150710) | WLA DX | 4,8 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-124650](https://www.cve.org/CVERecord?id=CVE-2026-124650) | Qt | 4 (4.0) · Médio | Confirmar com o mantenedor |
| [CVE-2026-121844](https://www.cve.org/CVERecord?id=CVE-2026-121844) | Produtos Red Hat | 9,1 (3.1) · Crítico | Confirmar com o mantenedor |
| [CVE-2026-150775](https://www.cve.org/CVERecord?id=CVE-2026-150775) | rancher-desktop | 2,4 (4.0) · Baixo | Confirmar com o mantenedor |
| [CVE-2026-151194](https://www.cve.org/CVERecord?id=CVE-2026-151194) | Colorbox module | 2,1 (4.0) · Baixo | Confirmar com o mantenedor |
| [CVE-2026-151195](https://www.cve.org/CVERecord?id=CVE-2026-151195) | Colorbox module | 2,1 (4.0) · Baixo | Confirmar com o mantenedor |
| [CVE-2026-150785](https://www.cve.org/CVERecord?id=CVE-2026-150785) | jan | 2 (4.0) · Baixo | Confirmar com o mantenedor |
| [CVE-2026-149260](https://www.cve.org/CVERecord?id=CVE-2026-149260) | ClearPress | Sem nota no registro consultado | Confirmar com o mantenedor |
| [CVE-2026-149261](https://www.cve.org/CVERecord?id=CVE-2026-149261) | ClearPress | Sem nota no registro consultado | Confirmar com o mantenedor |
| [CVE-2026-149263](https://www.cve.org/CVERecord?id=CVE-2026-149263) | ClearPress | Sem nota no registro consultado | Confirmar com o mantenedor |
| [CVE-2026-149264](https://www.cve.org/CVERecord?id=CVE-2026-149264) | ClearPress | Sem nota no registro consultado | Confirmar com o mantenedor |
| [CVE-2026-149265](https://www.cve.org/CVERecord?id=CVE-2026-149265) | ClearPress | Sem nota no registro consultado | Confirmar com o mantenedor |
| [CVE-2026-149266](https://www.cve.org/CVERecord?id=CVE-2026-149266) | ClearPress | Sem nota no registro consultado | Confirmar com o mantenedor |
| [CVE-2026-149267](https://www.cve.org/CVERecord?id=CVE-2026-149267) | ClearPress | Sem nota no registro consultado | Confirmar com o mantenedor |
| [CVE-2026-129847](https://www.cve.org/CVERecord?id=CVE-2026-129847) | Mail-DKIM2 | Sem nota no registro consultado | Confirmar com o mantenedor |
| [CVE-2026-129848](https://www.cve.org/CVERecord?id=CVE-2026-129848) | Mail-DKIM2 | Sem nota no registro consultado | Confirmar com o mantenedor |
| [CVE-2026-129849](https://www.cve.org/CVERecord?id=CVE-2026-129849) | Mail-DKIM2 | Sem nota no registro consultado | Confirmar com o mantenedor |
| [CVE-2026-124547](https://www.cve.org/CVERecord?id=CVE-2026-124547) | TimeDate | Sem nota no registro consultado | Confirmar com o mantenedor |
| [CVE-2026-124548](https://www.cve.org/CVERecord?id=CVE-2026-124548) | TimeDate | Sem nota no registro consultado | Confirmar com o mantenedor |

## Cobertura e critérios

- Janela de 13/12/2026 às 05h a 14/12/2026 às 05h em Campo Grande/MS (09:00 UTC nos dois dias; início incluído, fim excluído).
- NVD API 2.0: consultas por publicação e modificação sem resposta utilizável. Totais nulos, não zero. Alternativa primária: histórico de CVEProject/cvelistV5 cobre os dois lados da janela. Datas de 214 registros CNA conferidas: 172 publicações e 42 revisões de CVEs anteriores. São números do CVE Program, não do NVD. O JSON mantém as 172 publicações e 5 revisões com mudança defensiva material verificável, sem duplicatas. Alterações de metadados, de ordenação ou sem efeito defensivo confirmado ficaram fora.
- KEV: catálogo oficial versão 2026.12.11, 1.826 entradas, liberado em 11/12 às 20:18 UTC. As fichas não constam desse instantâneo. Como ele antecede a janela, o total de novas inclusões nesse recorte permanece nulo. Ausência no catálogo consultado não implica ausência de exploração.
- FIRST EPSS: endpoint geral com referência de 13/12; consultas por CVE/lote sem resultado utilizável, escores nulos (não zero). CVSS indica severidade técnica; EPSS estima probabilidade e KEV registra exploração conhecida.
- Camada de fornecedores: registros de 16 CNAs verificados. Índices Red Hat, FFmpeg, undici e AVideo consultados. MSRC abriu sem dados utilizáveis; GitHub Global Security Advisories, GHES, Ping Identity e dotCMS não forneceram consulta temporal utilizável. Isso não equivale a ausência de avisos.
- Camada de pesquisa: índices Cisco Talos, Google Threat Intelligence e Check Point Research consultados; TrendAI ZDI e CrowdStrike sem resposta utilizável. Cobertura parcial, sem inferir ausência de publicações.
- Notas CVSS são atribuídas ao CNA do registro, preferindo a versão 4.0 quando publicada. Ajuste a prioridade à exposição, ao impacto e à correção aplicável. A nota não comprova ataque no seu ambiente.

[CVE Program — fonte estruturada](https://github.com/CVEProject/cvelistV5) · [NVD API 2.0 — documentação](https://nvd.nist.gov/developers/vulnerabilities) · [CISA KEV — espelho oficial](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json) · [FIRST EPSS](https://www.first.org/epss/) · [Red Hat Security](https://access.redhat.com/security/security-updates/) · [FFmpeg](https://www.ffmpeg.org/security.html)

Confirme a versão em execução, a condição de exposição e as instruções do fornecedor. Nem nota alta comprova ataque, nem falta de dado comprova baixo risco.
