# Radar das Vulnerabilidades — 10 de dezembro de 2026

Janela de referência: **09/12/2026 às 05:00 até 10/12/2026 às 05:00**, horário de Campo Grande (UTC−04:00), início incluído e fim excluído. Datas do KEV são civis e não equivalem ao horário de publicação no NVD.

## Resumo executivo

**A nota não é a fila de correção.** O Cisco Secure Email Gateway tem CVSS 6,5, mas o fabricante classifica o impacto do boletim como crítico e informa exploração ativa. Confirme primeiro a versão do motor Anti-Spam nos appliances em uso. No mesmo plantão, trate o .NET Framework em servidores IIS expostos e o BIG-IP APM com perfil VDI habilitado, se afetados.

- **NVD:** 895 CVEs publicadas, 2.164 modificadas e 1.269 apenas modificadas após retirar rejeitadas. Não some novos e modificados como se fossem publicações diferentes.
- **CISA KEV:** seis inclusões com data civil de 09/12, em catálogo com 1.821 registros verificados.
- **Seleção do dia:** **226 CVEs** distintas no [JSON versionado](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-10-radar-de-vulnerabilidades.json), além dos destaques e ações abaixo. Isso é um recorte defensivo, não um inventário do seu parque.
- **EPSS:** 67 scores atribuídos à data em que estavam disponíveis. Score ausente não é zero; CVSS, EPSS e KEV respondem a perguntas diferentes.

## Prioridades práticas e novas entradas KEV

| Prioridade | Registro | Produto | CVSS | Entrada KEV | EPSS |
| --- | --- | --- | --- | --- | --- |
| Imediata | [CVE-2026-131530](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) | Secure Email Gateway | 6,5 (3.1, média; Cisco CNA) | 09/12 | Não disponível |
| Imediata | [CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) | .NET Framework | 9,8 (3.1, crítica; Microsoft CNA) | 09/12 | 9,18% em 2026-12-09 |
| Imediata | [CVE-2026-145717](https://my.f5.com/manage/s/article/K000163963) | BIG-IP APM | 9,3 (4.0, crítica; F5 CNA) | 09/12 | Não disponível |
| Alta | [CVE-2026-144435](https://my.f5.com/manage/s/article/K000163962) | AI Guardrails e AI Red Team | 8,5 (4.0, alta; F5 CNA) | 09/12 | Não disponível |
| Alta | [CVE-2026-52910](https://ubuntu.com/security/notices/USN-8919-1) | Kernel Linux | 7,8 (3.1, alta; Linux CNA) | 09/12 | 0,16% em 2026-12-09 |
| Planejada | [CVE-2026-23871](https://www.whatsapp.com/security/advisories/2026) | WhatsApp e WhatsApp Business para Android | 3,5 (3.1, baixa; Meta CNA) | 09/12 | 0,48% em 2026-12-09 |

Prioridades são condicionais ao inventário, à exposição e à versão. Prazo do KEV se refere ao contexto federal dos EUA, não a uma obrigação brasileira.

## Detalhes e ações

### Cisco — Secure Email Gateway (CVE-2026-131530)

Falha de segurança no motor antispam, com exploração observada pelo Cisco PSIRT em dezembro. O boletim tem impacto crítico, apesar da nota-base 6,5.

- **Escopo:** Cisco Secure Email Gateway físico ou virtual com motor Anti-Spam anterior à versão fixa. Secure Email and Web Manager e Secure Web Appliance não são afetados segundo a Cisco. A Cisco informou que o Secure Email Cloud Gateway já recebeu a correção.
- **Priorize quando:** Se a organização usa o appliance e a versão do motor não foi confirmada como corrigida.
- **Correção verificada:** Motor Anti-Spam 3.13.3-118 ou posterior em AsyncOS licenciado e suportado.
- Confirme a versão efetiva do Anti-Spam engine e aplique a atualização oficial se for anterior a 3.13.3-118.
- Se houver suspeita de comprometimento, preserve evidências e acione resposta a incidentes e Cisco TAC antes de reiniciar ou reconstruir. Atualizar não encerra uma investigação.
- Para o serviço gerenciado, verifique notificações e siga as orientações dirigidas ao seu ambiente.
- **Fonte oficial:** [Cisco PSIRT](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW).

### Microsoft — .NET Framework (CVE-2026-142748)

Falha crítica de execução remota de código no .NET Framework; inclusão no KEV em 09/12 após o boletim Microsoft de 08/12.

- **Escopo:** Versões de .NET Framework 3.5 e 4.6.2 a 4.8.1 nos pares de Windows e runtime listados no MSRC. Priorize servidores IIS que hospedam ASP.NET clássico exposto. Não é um aviso genérico para .NET moderno.
- **Priorize quando:** Se há aplicação ASP.NET em IIS exposta e o pacote específico ainda não foi aplicado.
- **Correção verificada:** Atualização de segurança de dezembro de 2026 do .NET Framework por versão/Windows.
- Identifique a versão de Windows e de .NET Framework; aplique o pacote correspondente da tabela MSRC, preferindo primeiro os serviços IIS expostos.
- Se houver suspeita de intrusão, preserve os registros e acione resposta; a atualização não remove comprometimento anterior.
- CrowdStrike relatou resposta a exploração em 09/12. Use telemetria defensiva e não presuma que todo IIS está afetado.
- **Fonte oficial:** [Microsoft MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748).

### F5 — BIG-IP APM (CVE-2026-145717)

Falha crítica de execução remota de código no BIG-IP APM. A F5 informou exploração e o CVE entrou no KEV.

- **Escopo:** Apenas BIG-IP com APM provisionado e perfil VDI configurado nas versões listadas. Não estenda para produtos F5 sem esta configuração.
- **Priorize quando:** Se há perfil VDI configurado no BIG-IP APM exposto.
- **Correção verificada:** Hotfix 21.1.0.4.0.48.3-ENG (linha 21.1); Hotfix 17.5.1.11.0.177.12-ENG (consulte o build aplicável ao ramo 17 com a F5).
- Identifique a configuração APM/VDI e siga a matriz de hotfix de engenharia e instruções de suporte para a linha.
- Se não puder corrigir imediatamente, contate o suporte F5 para a mitigação oficial e acione sua resposta a incidentes se houver suspeita.
- **Fonte oficial:** [F5 PSIRT](https://my.f5.com/manage/s/article/K000163963).

### F5 — AI Guardrails e AI Red Team (CVE-2026-144435)

Falha de autorização na interface de administração dos produtos F5 AI Guardrails e F5 AI Red Team; consta no KEV de 09/12.

- **Escopo:** Produtos nas linhas 10.x listadas. O boletim descreve necessidade de acesso autenticado. F5 AI Gateway não é afetado segundo o fornecedor.
- **Priorize quando:** Se a interface é acessível a usuários que não sejam completamente confiáveis.
- **Correção verificada:** 10.160.5.1.
- Atualize para 10.160.5.1 ou versão posterior corrigida e suportada.
- Até atualizar, restrinja acesso conforme a orientação do fornecedor; revise acessos e permissões.
- **Fonte oficial:** [F5 PSIRT](https://my.f5.com/manage/s/article/K000163962).

### Linux — Kernel Linux (CVE-2026-52910)

Falha de segurança de memória no kernel Linux. A entrada é antiga; o sinal novo é a inclusão no KEV de 09/12.

- **Escopo:** Versões de kernel específicas e backports por distribuição. A presença de Linux por si só não indica vulnerabilidade; confira pacote, variante e patch efetivamente em execução.
- **Priorize quando:** Se o parque roda uma variante de kernel afetada sem correção/backport.
- **Correção verificada:** Ubuntu linux genérico: 7.0.0-31.31 (26.04 LTS); Ubuntu linux genérico: 6.8.0-146.146 (24.04 LTS); Ubuntu linux genérico: 5.15.0-198.208 (22.04 LTS); Para outros ramos, confirme no comunicado da distribuição.
- Aplique o pacote de segurança correspondente à variante da distribuição, planeje o reinício quando necessário e valide o kernel efetivamente em execução.
- Em ambiente gerenciado, solicite confirmação do fornecedor; se houver suspeita, preserve evidências e investigue.
- **Fonte oficial:** [Ubuntu Security](https://ubuntu.com/security/notices/USN-8919-1).

### Meta — WhatsApp e WhatsApp Business para Android (CVE-2026-23871)

Falha de privacidade que poderia revelar o endereço IP. A vulnerabilidade foi divulgada antes; a novidade é a inclusão no KEV de 09/12.

- **Escopo:** WhatsApp e WhatsApp Business para Android abaixo das versões fixas. A nota da Meta não afirma acesso ao conteúdo das mensagens nem estende este CVE para iOS.
- **Priorize quando:** Se aparelho Android usa versão anterior à corrigida ou há dúvida sobre a versão instalada.
- **Correção verificada:** WhatsApp Android 2.26.17.4; WhatsApp Business Android 2.26.17.4.
- Atualize o app oficial para a versão mais recente na loja oficial e confira se a atualização concluiu; em frota corporativa, valide o inventário Android.
- **Fonte oficial:** [WhatsApp Security / Meta](https://www.whatsapp.com/security/advisories/2026).

## Visão por tecnologia

- **CI/CD e desenvolvimento:** o boletim de [Jenkins](https://www.jenkins.io/security/advisory/2026-12-09/) corrige componentes distintos; confira os plugins realmente instalados e suas versões, incluindo Git client 6.7.2. [GitLab CE/EE](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-3-released/) publicou 19.6.3, 19.5.10 e 19.4.12 para ambientes autogerenciados. GitLab.com e GitLab Dedicated já estão cobertos segundo o fornecedor.
- **Perímetro e acesso remoto:** compare versão e configuração antes de escolher hotfix. [Palo Alto Networks](https://security.paloaltonetworks.com/CVE-2026-0342) indica builds por ramo e casos com data estimada, não um único pacote universal. Em [Fortinet](https://www.fortiguard.com/psirt/) use a matriz por produto/linha; não reutilize correção de um produto homônimo.
- **Dependências:** advisories reviewed com CVE incluem pacotes NuGet, npm, PyPI, Maven, Go e outros. Confira dependências transitivas e o lockfile; preserve a faixa e corrija no ramo apropriado. Os advisories de 09/12 sem CVE atribuído não entram no esquema v1.
- **Aplicações corporativas:** siga a matriz de [Atlassian Data Center](https://confluence.atlassian.com/security/security-bulletin-december-9-2026-1904017739.html) e o boletim [AWS RES](https://aws.amazon.com/security/security-bulletins/2026-211-aws/). Não trate uma correção de dependência como risco idêntico para cada produto que a incorpora.

## Checklist

1. Compare os casos KEV e produtos expostos com o inventário e versões realmente em execução.
2. Confirme o pacote/hotfix por produto, modalidade e linha; organize as correções visíveis à internet primeiro, sem perder casos com evidência de exploração.
3. Preserve evidências e envolva resposta a incidentes se houver sinal de comprometimento. Correção instalada não é atestado de ambiente limpo.
4. Valide a versão depois da manutenção e registre responsáveis e exceções.

## Fontes e metodologia

- [NVD API 2.0: documentação](https://nvd.nist.gov/developers/vulnerabilities), [CVE Program](https://www.cve.org/), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), [espelho oficial fixado](https://github.com/cisagov/kev-data/blob/95d8a491b664e83433f42c1dbbec173a53182d21/known_exploited_vulnerabilities.json) e [FIRST EPSS](https://www.first.org/epss/api).
- [GitHub Advisory Database](https://github.com/advisories), [API de advisories públicos](https://docs.github.com/en/rest/security-advisories/global-advisories), [Microsoft MSRC](https://msrc.microsoft.com/update-guide/releaseNote/2026-Dec) e [FortiGuard PSIRT](https://www.fortiguard.com/psirt/).
- NVD API 2.0, janela inclusiva no início/exclusiva no fim: 913 resultados brutos publicados e 2183 modificados, em 1 e 2 páginas, respectivamente. Após excluir REJECTED e validar timestamps/IDs únicos, 895 publicados, 2164 modificados e 1269 apenas modificados. As categorias se sobrepõem.
- CISA KEV 2026.12.09 de 09/12 às 20:16:27 UTC, 1.821 registros únicos; endpoint oficial direto retornou 403, substituído pelo espelho oficial cisagov/kev-data no commit 95d8a491b664e83433f42c1dbbec173a53182d21. As seis inclusões usam a data civil dateAdded de 09/12, não um timestamp individual.
- FIRST EPSS 09/12: 67 CVEs desta seleção com score retornado. O campo ausente fica nulo, inclusive para publicações novas; não significa zero. A consulta adicional de 10/12 para os destaques não respondeu.
- GitHub Global Security Advisories, somente reviewed e janela verificada: 77 publicações e 120 atualizações (1 e 2 páginas). O feed só inclui CVEs com identificação, pacote e documentação verificáveis; atualização de metadados sem fato defensivo novo não gera item.
- A cobertura é editorial e não exaustiva. Inclui novos registros NVD com escopo confirmado no CVE Program dos grupos de infraestrutura revisados e advisories de dependências, mesmo sem espaço no vídeo. Unaffected no CNA não é sinônimo de corrigido: só se publica transição comprovada ou release indicado. A lista pública não consolida automaticamente todos os comunicados de fornecedores nem reclassifica produtos de terceiros.
- Fornecedores com entradas verificadas: Cisco PSIRT, MSRC, F5, WhatsApp/Meta, Ubuntu/Red Hat, Fortinet, Palo Alto Networks, Jenkins, GitLab, Atlassian, AWS, e mantenedores por CVE Program ou advisory revisado. A matriz do fabricante é superior a uma equivalência genérica de versão entre produtos, SaaS e distribuições.
- Outras checagens públicas: calendário do GHES, notas de PingOne, canais públicos do dotCMS, FFmpeg e advisories undici/AVideo na consulta editorial; sem novo item validado no recorte. SECADV202607 e portais restritos não foram presumidos consultados em área autenticada.
- Pesquisa de referência: CrowdStrike relatou exploração de .NET Framework e ZDI divulgou item Allegra de 09/12; fontes pesquisadas para Talos, Mandiant/GTIG, Rapid7, Check Point e CERT.br não foram tratadas como confirmação independente de cada CVE. Nenhum dado de cliente ou ambiente próprio foi inferido.
- CVSS usa um escore por CVE, com preferência por NIST quando há avaliação própria, senão fornecedor/CNA ou advisory revisado, versão declarada. Uma classificação sem escore explícito não é um CVSS numérico. Ausência em KEV não prova ausência de exploração.

Confira a cobertura e as referências por registro no [JSON da edição](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-10-radar-de-vulnerabilidades.json).
