# Radar das Vulnerabilidades · 06/12/2026

**Antes do próximo build:** confira a versão de pnpm no CI. Para lojas WordPress, confira os plugins: o FireBox é um exemplo de atualização que não vem só por atualizar o núcleo. Não há confirmação de incidentes nos seus ambientes.

**Janela:** 05/12 05h a 06/12 05h (fim exclusivo), Campo Grande. **555** CVEs publicadas no NVD e **1.115** modificadas, das quais **560** já eram anteriores. Entre as publicadas: 26 críticas, 181 altas, 300 médias, 29 baixas e 19 sem CVSS 3.x/4.0. Os números não devem ser somados.

**[JSON com 51 CVEs verificadas](../../dados/2026-12-06-radar-de-vulnerabilidades.json)** · [Esquema v1](../../dados/schema/v1.json). A seleção inclui 27 CVEs Dell, 14 Undici e 10 casos de outros produtos. Uma atualização pode corrigir várias CVEs; o JSON preserva os registros separados. Esta é uma seleção editorial, não uma lista completa do NVD.

## Por onde começar

| Produto | CVE / CVSS | Versão ou ação |
|---|---|---|
| pnpm | [CVE-2026-145650](https://nvd.nist.gov/vuln/detail/CVE-2026-145650) · 10,0, 4.0, VulnCheck/CNA | Da 12.0.0 até antes da 12.10.0. Atualize para [12.10.0](https://github.com/pnpm/pnpm/releases/tag/v12.10.0) ou posterior e confira a versão executada pelo CI. |
| FireBox para WordPress | [CVE-2026-142640](https://nvd.nist.gov/vuln/detail/CVE-2026-142640) · 9,8, 3.1, Wordfence/CNA | Até 3.1.17. Atualize o [plugin](https://wordpress.org/plugins/firebox/#developers) para 3.1.18 ou posterior; valide contas administrativas. |
| Essential Widgets para WordPress | [CVE-2026-142685](https://nvd.nist.gov/vuln/detail/CVE-2026-142685) · 9,8, 3.1, Wordfence/CNA | Até 3.2.1. Atualize o [plugin](https://wordpress.org/plugins/essential-widgets/#developers) para 3.2.2 ou posterior. Não é uma falha do núcleo do WordPress. |
| LiteLLM Enterprise Proxy | [CVE-2026-145672](https://nvd.nist.gov/vuln/detail/CVE-2026-145672) · 10,0, 4.0, VulnCheck/CNA | Confirme se usa a edição Enterprise Proxy. O mantenedor lista 1.103.10, 1.104.8, 1.105.6 e 1.106.5 para suas respectivas linhas. |
| Dell Secure Connect Gateway Virtual Edition | 27 CVEs; maior nota da seleção: [CVE-2026-81216](https://nvd.nist.gov/vuln/detail/CVE-2026-81216) · 8,6, 3.1, Dell/CNA | Compare com [DSA-2026-507](<https://www.dell.com/support/kbdoc/en-cv/000534756/dsa-2026-507-security-update-for-dell-secure-connect-gateway-virtual-edition-multiple-vulnerabilities-version-2>); Virtual Edition em build inferior a 5.36.00.16 deve ser atualizada conforme o boletim. |
| Undici | 14 CVEs; por exemplo, [CVE-2026-137980](https://nvd.nist.gov/vuln/detail/CVE-2026-137980) · 7,5, 3.1, OpenJS Foundation/CNA | Confira as faixas por CVE. O lote inclui [correções do projeto](https://github.com/nodejs/undici/releases) nas linhas 6.29.2, 7.30.4 e 8.14.1. Para biblioteca embutida no Node.js, confira o aviso do runtime. |

**Complemento sem CVE:** a página de segurança do AVideo publicou dois avisos na janela, sem identificador CVE ou versão corrigida indicados no momento da consulta. Não entram no esquema v1. Quem usa o produto deve acompanhar a [página oficial de segurança](https://github.com/WWBN/AVideo/security) e confirmar a orientação do mantenedor antes de promover atualização. Não foi verificada exploração real.

## Checklist defensivo

1. Compare as versões realmente executadas com o inventário, incluindo dependências transitivas, imagens, serviços e plugins ativos.
2. Priorize o caso aplicável ao serviço exposto ou ao ativo que controla o build. Nota alta não substitui contexto.
3. Atualize na linha correta, valide o serviço após o patch e revise logs se houver sinais de atividade inesperada.
4. Não confunda publicação de CVE com divulgação inédita do fornecedor, nem ausência no KEV com ausência de exploração.

## Fontes e metodologia

- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities): publicações e modificações consultadas separadamente, com rejeitadas excluídas. Pontuações são acompanhadas da fonte e versão; quando não há nota NVD, foi usada nota CNA registrada.
- [CISA KEV, espelho oficial fixado](https://github.com/cisagov/kev-data/blob/3e9ea62d609114762f7e6d3d210bfb89eb8bac66/known_exploited_vulnerabilities.json): o endpoint direto respondeu 403. O snapshot 2026.12.04, liberado às 18h49 UTC de 04/12, tem 1.814 entradas; não mostra novas inclusões na janela. As CVEs selecionadas não constam nesse snapshot. [FIRST EPSS](https://www.first.org/epss/data.html) não forneceu valores para a seleção nas consultas realizadas; os campos ficaram nulos.
- [GitHub Global Security Advisories](https://docs.github.com/en/rest/security-advisories/global-advisories): na consulta reviewed da janela, 0 publicações e 2 atualizações, sem mudança defensiva confirmada para promoção. Os advisories de repositórios específicos foram consultados separadamente; o lote Undici já tinha avisos do mantenedor em 04/12. Dell também já tinha boletim; publicação no NVD é o sinal novo de ambos nesta edição.
- Consultas adicionais: MSRC, Ping Identity, dotCMS, GHES, FFmpeg, Fortinet, Palo Alto, ZDI, Rapid7, CrowdStrike e Check Point; sem novo destaque com base temporal e orientação verificadas para esta seleção. Red Hat, Cisco/Talos, Google Threat Intelligence/Mandiant e Microsoft Threat Intelligence tiveram 403 na tentativa de acesso direto. Isso limita a cobertura, não prova ausência de novidades.

Material defensivo. Confirme o produto, a linha e o escopo no aviso oficial.
