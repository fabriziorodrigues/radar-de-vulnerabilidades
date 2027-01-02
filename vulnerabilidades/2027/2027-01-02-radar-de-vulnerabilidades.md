# Radar das Vulnerabilidades — 02/01/2027

Janela: 01/01/2027 às 05h até 02/01/2027 às 05h (America/Campo_Grande; início inclusivo, fim exclusivo).

## Resumo executivo

- **247 fichas** distintas com produto e registro CVE identificados: 14 críticas, 92 altas, 115 médias, 25 baixas e 1 sem classificação.
- NVD: 247 publicadas, 268 modificadas; **21 apenas modificadas** (não somar as três contagens).
- KEV: nenhuma inclusão civil em 01/01 no catálogo oficial disponível (versão de 31/12). Ausência no KEV não exclui exploração.
- EPSS: 8 fichas com valores; demais não disponíveis, não zero.
- Prioridade de destaque: o plugin TranslatePress para WordPress, CVSS 9,8, quando presente na configuração afetada. Não é falha de todo WordPress.
- [Dados completos da edição (JSON v1)](../../dados/2027-01-02-radar-de-vulnerabilidades.json).

## Destaques para triagem

|Produto|CVE|CVSS (versão e emissor)|KEV|EPSS|Correção|
|---|---|---|---|---|---|
|TranslatePress – Multilingual para WordPress|CVE-2026-156503|9.8 (3.1, Wordfence CNA)|não consta|não disponível|3.4.4|
|Paid Memberships Pro|CVE-2026-163881|8.2 (4.0, VulnCheck CNA)|não consta|não disponível|3.8.8|
|RouterOS|CVE-2026-52346|4.8 (3.1, MITRE CNA)|não consta|não disponível|7.21.4 long-term, 7.22.2 stable|
|7-Zip|CVE-2026-163903|4.8 (4.0, VulnCheck CNA)|não consta|não disponível|26.07|

### 7-Zip — CVE-2026-163903

Exposição limitada de memória ao processar certos arquivos compactados.
- Condição: Processamento de arquivos de origem não confiável.
- Versões afetadas: anterior a 26.07.
- Ação: Atualize pelo canal oficial e evite extrair arquivos de origem duvidosa.
- Referências: [Igor Pavlov](https://github.com/ip7z/7zip/releases/tag/26.07) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-163903) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163903)

### RouterOS — CVE-2026-52346

Falha pode interromper o roteador ou expor uma quantidade limitada de memória.
- Condição: Somente configurações com regras de firewall que correspondem a conexões TLS; leitura de memória exige acesso administrativo.
- Versões afetadas: anterior a 7.21.4, 7.22.x anterior a 7.22.2.
- Ação: Atualize na janela de manutenção; confira se a função é usada e minimize exposição.
- Referências: [MikroTik](https://mikrotik.com/supportsec/cve-2026-52346/) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-52346) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-52346)

### Paid Memberships Pro — CVE-2026-163881

Possível divulgação indevida de arquivos de usuários.
- Condição: Plugin instalado em WordPress; atenção a sites com uploads de membros.
- Versões afetadas: anterior a 3.8.8.
- Ação: Atualize; revise proteção de arquivos existentes e avalie exposição anterior.
- Referências: [Stranger Studios](https://github.com/strangerstudios/paid-memberships-pro/releases/tag/3.8.8) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-163881) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163881)

### TranslatePress – Multilingual para WordPress — CVE-2026-156503

Exposição de informações sensíveis associadas à recuperação de senha, com possibilidade de comprometimento de contas.
- Condição: Sites Apache com layout padrão de configuração WordPress e ao menos um idioma de tradução configurado, conforme CNA.
- Versões afetadas: até 3.4.3.
- Ação: Atualize o plugin para 3.4.4 ou posterior; revise contas, sessões, logs e exposição anterior; acione resposta a incidentes quando houver indícios.
- Referências: [TranslatePress](https://plugins.svn.wordpress.org/translatepress-multilingual/tags/3.4.4/readme.txt) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-156503) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156503)

A correção RouterOS foi anunciada em setembro de 2026 e o registro entrou na janela NVD de hoje; não se trata de nova correção ou ataque confirmado. Os demais destaques são registros recentes, não evidência de incidente.

## Visão por tecnologia

- Aplicações web, plataformas de colaboração e plugins WordPress: inventário de versões, segregação de acesso, atualização e revisão de registros.
- Roteadores e bibliotecas de rede: revise configuração e superfície exposta, programe atualização conforme boletim.
- Utilitários e bibliotecas: atualize dependências pelo mantenedor; prefira arquivos confiáveis.

## Checklist defensivo

1. Identifique produto, versão e configuração realmente presentes.
2. Compare com boletim oficial e priorize ativos expostos e exploração catalogada.
3. Valide a correção em ambiente de teste e atualize com plano de reversão.
4. Se houver indícios de exposição, preserve evidências, revise credenciais/sessões conforme o caso e acione resposta a incidentes.
5. Revise novamente quando fornecedor ou KEV publicar desdobramento.

## Fontes e metodologia

- NVD API 2.0: consulta de publicação informou 247 resultados e retornou 238 registros únicos; consulta de modificação informou e retornou 268 únicos, incluindo os nove publicados faltantes por data de publicação. União reconciliada: 247 publicados, 21 apenas modificados. Mudanças antigas sem novidade defensiva verificada não incluídas automaticamente.
- CISA KEV: catálogo oficial 2026.12.31, lançado 2026-12-31T16:00:17.7836Z; nenhuma inclusão com dateAdded 01/01. Ausência não exclui exploração.
- FIRST EPSS: 29 valores retornados para todos os IDs consultados; ausência = null.
- GitHub Global Security Advisories (reviewed): consultas published e updated retornaram 0 e 1 registros respectivamente; cobertura parcial, não equivale a todos os avisos.
- CNA/CVE Program via registros NVD; fontes complementares consultadas: WordPress/TranslatePress, MikroTik, releases GitHub (7-Zip e Paid Memberships Pro), Red Hat e MSRC (busca pública sem novo destaque validado). Demais fornecedores não cobertos integralmente.
- Fichas são triagem defensiva; versões e correções preenchidas somente quando verificadas, demais null. Produto extraído do registro ou referência oficial; versões e particularidades exigem leitura do aviso. Exclusão de repetidos, registros rejeitados ou sem produto inequívoco.

- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities)
- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [FIRST EPSS](https://www.first.org/epss/api)
- [GitHub Global Security Advisories](https://github.com/advisories)
- [CVE Program](https://www.cve.org/)

CVSS mede gravidade técnica, EPSS estima probabilidade de exploração e KEV registra exploração conhecida. Nenhuma métrica isolada determina o risco de um ambiente específico. A triagem de dados não comprova presença ou comprometimento.
