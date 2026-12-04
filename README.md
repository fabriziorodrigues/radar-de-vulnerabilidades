
![Radar de Vulnerabilidades, por O Cara da Barba](assets/radar-banner.svg)

# Radar de Vulnerabilidades

Relatório diário em português para quem precisa decidir **o que corrigir primeiro**. Cada edição separa a severidade técnica da urgência prática e indica a fonte e a próxima ação defensiva.

## O que você encontra

- **Resumo das últimas 24 horas:** janela em horário de Campo Grande, publicações no NVD e mudanças relevantes quando verificadas.
- **Tabela de prioridades:** CVE, produto e versões aplicáveis, CVSS e sua versão, indicação do catálogo CISA KEV, EPSS quando disponível e orientação de correção.
- **O que fazer agora:** avisos oficiais, atualizações, medidas temporárias e um checklist de triagem. Os relatórios não incluem instruções de exploração.

**Como interpretar:** o CVSS mede severidade; o EPSS estima a probabilidade de exploração em 30 dias; o KEV registra exploração conhecida. A ausência no KEV não comprova que uma falha nunca foi explorada. Aplique a prioridade ao seu inventário, à exposição e à criticidade dos seus sistemas.

## Edições

Os relatórios são organizados por ano e pelo dia da edição em Campo Grande:

```text
vulnerabilidades/
└── 2026/
    └── 2026-12-04-radar-de-vulnerabilidades.md
```

[Arquivo de 2026](vulnerabilidades/2026/) · [Primeira edição: 04/12/2026](vulnerabilidades/2026/2026-12-04-radar-de-vulnerabilidades.md)

O relatório é publicado diretamente no GitHub. A produção de vídeo é independente e pode terminar depois.

## Sobre o autor

**Fabrizio Rodrigues**, criador do **O Cara da Barba**, é engenheiro de software e especialista em segurança da informação e privacidade. No canal, mostra como segurança digital e desenvolvimento seguro funcionam na prática.

[YouTube: O Cara da Barba](https://www.youtube.com/@ocaradabarba) · [Site oficial](https://ocaradabarba.com.br/) · [GitHub de Fabrizio](https://github.com/fabriziorodrigues)

## Fontes e escopo

[NVD](https://nvd.nist.gov/) · [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://www.first.org/epss/) · boletins oficiais vinculados em cada edição.

Material educacional e defensivo. Antes de atualizar a produção, confirme o produto, o build e a recomendação vigente do fornecedor. Este repositório não verifica se um ambiente específico está vulnerável.

