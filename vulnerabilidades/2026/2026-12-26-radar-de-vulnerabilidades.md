# Radar de Vulnerabilidades — 26/12/2026

Janela: 25/12/2026 05h00 a 26/12/2026 05h00 (America/Campo_Grande, início inclusivo e fim exclusivo).

## Resumo executivo

212 registros publicados e 273 modificados no NVD, dos quais 61 foram apenas modificados. São conjuntos sobrepostos, não 485 CVEs novas. A seleção editorial defensiva reúne 264 fichas únicas: 19 críticas, 109 altas, 125 médias e 11 baixas. A data do registro NVD não significa necessariamente que o fabricante lançou a correção hoje. O snapshot KEV disponível é de 23/12, portanto não comprova ausência de novas inclusões na janela. EPSS retornado para 76 CVEs consultadas; ausência significa indisponível.

## Prioridades práticas

| Produto | CVE | CVSS e emissor | Correção ou ação |
|---|---|---|---|
| @smenikdov/libreoffice-convert | CVE-2026-160131 | 9,3 crítica (4.0 VulnCheck CNA; 3.1 9,8) | Atualizar dependência para 1.0.6 ou superior corrigida |
| OpenStack Glance | CVE-2026-71196; CVE-2026-71197 | 8,3 e 7,0 altas (4.0 MITRE CNA) | Confirmar recursos de importação; aplicar linha corrigida |
| Stellar Cyber Server Sensor | CVE-2026-50319 | 6,1 média (3.1 MITRE CNA) | Atualizar sensores à versão 6.6.0 ou superior |

Todos os destaques ausentes no snapshot KEV consultado e sem EPSS retornado. Não é evidência de que estejam livres de exploração.

## Detalhes e ações

### Biblioteca npm @smenikdov/libreoffice-convert (CVE-2026-160131)

O registro NVD foi publicado em 26/12 UTC. Versões anteriores a 1.0.6 estão afetadas; há risco para confidencialidade, integridade e disponibilidade do processo de conversão. Esta é uma biblioteca npm específica, não o aplicativo LibreOffice em geral. Revise o inventário de dependências, priorize serviços que recebem documentos externos, atualize e valide em ambiente de teste. Revise permissões do serviço e indícios de comprometimento. Fontes: [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160131), [release 1.0.6](https://github.com/smenikdov/libreoffice-convert/releases/tag/v1.0.6).

### OpenStack Glance (CVE-2026-71196 e CVE-2026-71197)

O boletim original OSSA-2026-038 é de 03/09/2026; estes registros chegaram ao NVD em 26/12 UTC. Instalações que usam os recursos de importação web-download ou a localização HTTP de imagens podem comprometer a confidencialidade de recursos internos. A matriz oficial aponta versões corrigidas 30.2.1, 31.1.1 e 32.0.1, conforme a linha. Confira a configuração, aplique a manutenção e revise o isolamento de rede. Não trate o boletim como correção lançada hoje. Fontes: [OpenStack](https://security.openstack.org/ossa/OSSA-2026-038.html), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-71196), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-71197).

### Stellar Cyber Server Sensor (CVE-2026-50319)

A falha de autenticação local pode impactar a disponibilidade do sensor e a confidencialidade de metadados de configuração. O fabricante informa que as linhas até 6.5.x estão afetadas em Windows e Linux. Corrigida na 6.6.0. Atualizar a plataforma não basta: os sensores devem ser atualizados. O boletim antecede esta janela; o registro NVD é recente. Fontes: [Stellar Cyber](https://docs.stellarcyber.ai/prod-docs/7.0.x/Common/Reference-Security-Advisories.htm), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-50319).

## Visão por tecnologia e checklist

- Dependências de software: compare versão fixada e versão implantada, atualize dependências transitivas quando aplicável e teste.
- Infraestrutura em nuvem: valide recursos realmente ativados, limites de acesso e segmentação.
- Ferramentas de segurança: confira inventário dos sensores e a disponibilidade após atualização.
- Priorize produtos presentes e expostos; combine criticidade, exploração conhecida, função do ativo e alcance. Registre a ação e evidências da atualização.
- Nenhuma confirmação de exposição ou ataque contra ambientes brasileiros nesta edição.

## Dados e metodologia

[JSON de dados da edição](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-26-radar-de-vulnerabilidades.json) — esquema 1.0.0, uma ficha por CVE elegível, sem cota de vídeo. Inclui produto e escopo estruturados, versões quando confirmadas, CVSS, EPSS, KEV, prioridade e referências, sem código de exploração. Lacunas permanecem nulas. Não é cobertura universal.

- NVD API 2.0: consultas publicadas e modificadas separadas, 212/273; todos os resultados da paginação retornaram, excluídos REJECTED e repetições anteriores sem mudança material comprovada. [NVD](https://nvd.nist.gov/developers/vulnerabilities)
- CISA KEV: fallback oficial cisagov/kev-data, versão 2026.12.23, lançada 23/12 às 17:48:01 UTC; nenhum dateAdded 25/12 no snapshot (antecede a janela). [KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- FIRST EPSS: 76 valores retornados por consultas em lotes; ausências nulas. [FIRST](https://www.first.org/epss/)
- GitHub Advisories: 100 resultados de publicação (primeira página, cobertura parcial); atualização bloqueada HTTP 403. Avisos revisados com CVE e escopo. [GitHub Advisory Database](https://github.com/advisories)
- Busca de novos boletins MSRC, Cisco, Fortinet, Apple, Chrome, Red Hat, Ubuntu, Ping, dotCMS, GHES, FFmpeg e fontes setoriais Talos, ZDI, Mandiant, Rapid7 e Check Point sem novo aviso primário da janela confirmado nessa busca. Cobertura não integral; CrowdStrike, MS Threat Intelligence, undici e AVideo não consultados separadamente. Destaques confirmados nas fontes oficiais acima.
- CVSS NVD preferencial, senão CNA/ADP de versão mais recente. CVSS, EPSS, KEV e prioridade prática não significam a mesma coisa.
