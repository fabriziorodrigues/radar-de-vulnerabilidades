![Radar das Vulnerabilidades, por O Cara da Barba](assets/radar-banner.svg)

# Radar das Vulnerabilidades

Relatório diário em português para quem precisa decidir **o que corrigir primeiro**. O Radar reúne vulnerabilidades verificadas, separa severidade técnica de urgência prática e aponta a próxima ação defensiva.

**[Edições em Markdown](vulnerabilidades/2026/) · [Dados em JSON](dados/) · [Esquema JSON v1](dados/schema/v1.json) · [Canal no YouTube](https://www.youtube.com/@ocaradabarba)**

## O que é publicado

- **Markdown (`.md`):** resumo da janela, prioridades, escopo, correções e fontes. As edições ficam separadas por ano.
- **JSON (`.json`):** dados estruturados para consulta e integração. É mais abrangente que o vídeo: CVEs distintas mantêm registros próprios mesmo quando compartilham a mesma correção. Os arquivos ficam em `dados/`, sem subpastas de ano.
- **Vídeo:** é produzido separadamente para o canal O Cara da Barba. Traz os casos com orientações distintas, sem repetir a mesma ação só para mencionar cada CVE. A publicação dos arquivos no GitHub não depende da renderização.

A rotina inicia às **5h no horário de Campo Grande** (`America/Campo_Grande`). A data no nome do arquivo é a da edição nesse fuso, não necessariamente a data em que cada CVE foi publicada.

```text
vulnerabilidades/2026/2026-12-05-radar-de-vulnerabilidades.md
dados/2026-12-05-radar-de-vulnerabilidades.json
dados/schema/v1.json
```

Exemplo de 05/12/2026: [relatório](vulnerabilidades/2026/2026-12-05-radar-de-vulnerabilidades.md) · [JSON no GitHub](dados/2026-12-05-radar-de-vulnerabilidades.json) · [JSON bruto](https://raw.githubusercontent.com/fabriziorodrigues/radar-de-vulnerabilidades/main/dados/2026-12-05-radar-de-vulnerabilidades.json). O [relatório de 04/12](vulnerabilidades/2026/2026-12-04-radar-de-vulnerabilidades.md) é anterior ao formato JSON.

## Como consumir o JSON

Busque `dados/AAAA-MM-DD-radar-de-vulnerabilidades.json` na branch `main`. Use `schema_version` para validar o formato com o [esquema v1](dados/schema/v1.json). `window` traz início inclusivo, fim exclusivo e o deslocamento do fuso; `coverage` informa os totais da pesquisa e as limitações. `vulnerabilities` contém a seleção verificada, não uma cópia integral do NVD.

Exemplo de leitura com `curl` e `jq`:

```bash
curl -fsS 'https://raw.githubusercontent.com/fabriziorodrigues/radar-de-vulnerabilidades/main/dados/2026-12-05-radar-de-vulnerabilidades.json' \
  | jq -r '.vulnerabilities[] | [.cve, .product, .cvss.severity, .priority.level] | @tsv'
```

- **CVSS** (`cvss`): severidade técnica, com nota, versão e emissor. Não é a ordem de correção.
- **EPSS** (`epss`): probabilidade estimada de exploração nos próximos 30 dias. A escala no JSON é de **0 a 1**: `0.015` equivale a **1,5%**. Confira a data do valor.
- **CISA KEV** (`kev`): `true` indica presença no catálogo consultado; `false` indica que não foi encontrada nele, não que nunca houve exploração. O prazo `due_date_us_federal` diz respeito ao contexto federal dos EUA.
- **Prioridade** (`priority`): posição na edição, motivo e condição que precisa ser conferida no seu ambiente. Use também versões afetadas/corrigidas, ações e referências antes de gerar um alerta.

`null` indica dado ausente, não confirmado ou não aplicável. Leia `coverage.notes_pt_br` para identificar a lacuna; não converta `null` em `0` ou `false`. Para evitar duplicatas, use o identificador `cve` e compare mudanças relevantes, como nova correção, alteração de escopo ou inclusão no KEV. Uma edição pode receber complementos depois da primeira publicação. É um acervo público de triagem, não uma API com garantia de disponibilidade.

## Fontes e critérios

A base é o cruzamento de [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), [FIRST EPSS](https://www.first.org/epss/data.html), [registros CVE](https://www.cve.org/) e [GitHub Security Advisories](https://github.com/advisories). Avisos de fabricantes e mantenedores ajudam a confirmar versões, correções e impacto: [Microsoft MSRC](https://msrc.microsoft.com/update-guide), Ping Identity, [dotCMS](https://dev.dotcms.com/docs/manage/access-and-security/security-and-privacy/known-security-issues), [GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@latest/admin/release-notes), [FFmpeg](https://ffmpeg.org/security.html) e [Red Hat](https://access.redhat.com/security/data), entre outros.

Pesquisas originais de equipes como [Cisco Talos](https://talos.talosintelligence.com/vulnerability_reports), [Google Threat Intelligence/Mandiant](https://cloud.google.com/blog/topics/threat-intelligence) e [TrendAI ZDI](https://www.zerodayinitiative.com/advisories/published/) complementam a triagem quando pertinentes. Cada edição registra o que foi consultado e o que não pôde ser confirmado. Publicação no NVD, atualização de uma CVE e entrada no KEV são sinais distintos; a mesma falha citada por várias fontes conta uma vez.

Material educacional e defensivo. Confirme produto, build, exposição e recomendação vigente do fornecedor antes de agir. O Radar não testa nem diagnostica ambientes particulares.

## Sobre o autor

**Fabrizio Rodrigues**, criador do **O Cara da Barba**, é engenheiro de software e especialista em segurança da informação e privacidade. No canal, explica segurança digital e desenvolvimento seguro na prática.

[YouTube: O Cara da Barba](https://www.youtube.com/@ocaradabarba) · [Site oficial](https://ocaradabarba.com.br/) · [GitHub do Fabrizio](https://github.com/fabriziorodrigues)
