# Apostila de Estudo: Anatomia de Malwares, Proteção e Resposta em Nuvem

---

## Sumário

1. [Enquadramento do Módulo e Mentalidade de Estudo](#1-enquadramento-do-módulo-e-mentalidade-de-estudo)
2. [Taxonomia e Exemplos de Malware](#2-taxonomia-e-exemplos-de-malware)
3. [Isolamento e Construção de Ambiente Controlado](#3-isolamento-e-construção-de-ambiente-controlado)
4. [Ciclo Conceitual do Ransomware e Reversibilidade](#4-ciclo-conceitual-do-ransomware-e-reversibilidade)
5. [Ciclo Conceitual do Keylogger, Furtividade e Exfiltração](#5-ciclo-conceitual-do-keylogger-furtividade-e-exfiltração)
6. [Estratégias de Proteção e Defesa em Profundidade](#6-estratégias-de-proteção-e-defesa-em-profundidade)
7. [Ponte com Governação, Telemetria na AWS e Resposta a Incidentes](#7-ponte-com-governação-telemetria-na-aws-e-resposta-a-incidentes)
8. [Matriz de Análise: Fases, Sinais e Controles](#8-matriz-de-análise-fases-sinais-e-controles)

---

## 1. Enquadramento do Módulo e Mentalidade de Estudo

Estudar *malware* através de exemplos académicos serve para compreender **mecanismos de causa e efeito**, não para reproduzir intrusões[cite: 3]. Quando um analista lê a estrutura de um *script* de cifragem ou de captura de teclas, o ganho real está em responder a três perguntas:

* **O que o código tenta alterar ou observar?** (ficheiros, chaves criptográficas, eventos de entrada, sockets de saída)[cite: 3].
* **Que pressupostos operacionais ele exige?** (privilégios, permissões de escrita, ausência de *sandboxing*, conectividade *egress*).
* **Onde a defesa consegue interromper o ciclo antes do dano irreversível?**

---

## 2. Taxonomia e Exemplos de Malware

Na introdução ao tema, os exemplos de *malware* funcionam como arquétipos de impacto:

* **Impacto na disponibilidade e integridade:** famílias focadas em bloquear ou inutilizar dados (como o *ransomware*), cuja gravidade depende da extensão do escopo e da existência de cópias íntegras[cite: 3].
* **Impacto na confidencialidade e vigilância:** famílias focadas em recolher informação de forma persistente (como o *keylogger*), transformando interacções quotidianas em material de exfiltração[cite: 3].
* **Diferença entre intenção e vector:** a mesma linguagem ou biblioteca pode existir em ferramentas legítimas de acessibilidade, automação ou testes; o que define o risco é o contexto de execução, a autorização e os controlos em torno do ativo.

---

## 3. Isolamento e Construção de Ambiente Controlado

A etapa de construção do ambiente existe para eliminar a fronteira acidental entre estudo e produção[cite: 3]:

* **Separação de domínio:** máquinas virtuais isoladas, pastas de teste dedicadas e ausência de montagem de directórios pessoais ou unidades partilhadas reduzem o risco de contaminação colateral.
* **Reprodutibilidade:** snapshots limpos permitem comparar o estado anterior à simulação, o estado alterado e o estado restaurado.
* **Leitura ética de resultados:** observar um comportamento em laboratório valida hipóteses de detecção; não justifica extrapolações automáticas sem considerar EDR, políticas de execução e segmentação de rede reais.

---

## 4. Ciclo Conceitual do Ransomware e Reversibilidade

O percurso do módulo — criar funções, analisar o código, executar a cifragem e efectuar a decifragem — ilustra o *ransomware* como um processo de engenharia com pontos de controlo claros[cite: 3]:

### 4.1 Desenho funcional e leitura de código
Analisar as funções antes de assumir o resultado ajuda a distinguir:
* **Enumeração de alvos:** critérios de selecção de caminhos e extensões.
* **Gestão de material criptográfico:** como a chave é gerada, transportada ou exposta (um ponto crítico onde falhas de desenho em simulações ou ameaças reais podem impedir a recuperação).
* **Comunicação de impacto:** avisos ou instruções deixados após a transformação dos ficheiros.

### 4.2 Cifragem vs. decifragem
* A **cifragem** representa o momento de ruptura operacional: ficheiros legíveis passam a apresentar entropia elevada e perdem utilidade imediata para o utilizador[cite: 3].
* A **decifragem** em contexto de estudo demonstra que a reversibilidade técnica depende da posse e integridade da chave; em incidentes reais, a continuidade do negócio apoia-se sobretudo em **backups isolados/imutáveis** e processos testados de restauro.

---

## 5. Ciclo Conceitual do Keylogger, Furtividade e Exfiltração

O segundo eixo do módulo — concepção de `keylogger.py`, execução, invisibilidade, envio remoto e exportação controlada — expõe a cadeia clássica de vigilância e fuga de dados[cite: 3]:

### 5.1 Captura e execução
A observação de teclas opera sobre o fluxo de entrada do sistema ou da sessão. Em análise defensiva, o foco recai sobre permissões concedidas ao processo, integridade de dependências e comportamento anómalo de *listeners*.

### 5.2 Invisibilidade perante o utilizador
Tornar o componente menos visível (ocultação de janelas, nomes discretos, execução em segundo plano) reduz a detecção visual imediata, mas **não anula** a telemetria:
* Registos de criação de processos e linhas de comando.
* Comportamento heurístico de agentes de *endpoint*.
* Inconsistências entre inventário esperado e processos activos.

### 5.3 Envio remoto e exportação em ambiente controlado
A fase de envio remoto transforma um registo local num incidente de exfiltração[cite: 3]. A exportação em laboratório permite estudar:
* **Frequência e volume:** rajadas curtas vs. lotes periódicos.
* **Protocolos e destinos:** canais habituais (como correio/SMTP em cenários didáticos) que podem ser monitorizados, filtrados ou bloqueados na fronteira de saída.
* **Acoplamento a credenciais:** o risco adicional quando o canal de envio depende de segredos embutidos ou tokens expostos.

---

## 6. Estratégias de Proteção e Defesa em Profundidade

A secção de protecção consolida que nenhum controlo isolado neutraliza ambas as famílias de ameaças[cite: 3]:

* **Prevenção no *endpoint*:** antivírus/EDR com análise comportamental, controlo de aplicação (*allowlisting*), redução de privilégios administrativos e higiene de pacotes.
* **Controlo de rede e *egress*:** *firewalls*, segmentação, filtragem DNS/proxy e restrição de saídas não previstas para impedir exfiltração.
* **Isolamento e contenção:** *sandboxing*, VMs e quarentena de *hosts* comprometidos.
* **Resiliência de dados:** backups *offline* ou imutáveis, versionamento e exercícios regulares de recuperação.
* **Camada humana:** sensibilização contra engenharia social, MFA resistente a *phishing* e revisão de acessos.

---

## 7. Ponte com Governação, Telemetria na AWS e Resposta a Incidentes

Mesmo quando a origem do problema é um *script* local, a maturidade operacional exige correlacionar identidade, configuração e registo:

* **Identidade e segredos:** IAM Groups, IAM Roles (credenciais temporárias), IAM Identity Center e AWS Secrets Manager reduzem a superfície de credenciais reutilizáveis ou expostas.
* **Protecção e postura:** TLS/ACM, KMS/CloudHSM, AWS WAF, AWS Shield (Standard e Advanced), Amazon Inspector e Security Hub estruturam defesa em camadas.
* **Auditoria e observabilidade:** AWS CloudTrail, AWS Config, AWS Artifact e Amazon CloudWatch sustentam a reconstituição cronológica.
* **Disciplina de resposta:** tratar alertas como hipóteses, separar factos confirmados de suposições, explicitar lacunas e diferenciar contenção reversível (ex.: isolar rede ou suspender acesso temporariamente) de medidas irreversíveis ou de alto impacto.

---

## 8. Matriz de Análise: Fases, Sinais e Controles

| Fase do Ciclo | Risco Associado | Sinal / Evidência a Observar | Controle Prioritário |
| :--- | :--- | :--- | :--- |
| **Entrega e execução** | Execução não autorizada de *script* | Processos fora do padrão, alterações de *hash* | *Allowlisting*, EDR, menor privilégio |
| **Acesso a ficheiros / entrada** | Cifragem em massa ou escuta de teclas | Picos de I/O, hooks anómalos, avisos inesperados | Protecção de *endpoint*, *sandboxing* |
| **Exfiltração / envio** | Fuga de registos capturados | Ligações *egress* atípicas, tráfego SMTP/API anómalo | *Firewall*, proxy/DLP, bloqueio de saída |
| **Recuperação** | Indisponibilidade prolongada | Falha de restauro ou ausência de cópias íntegras | Backups imutáveis e testes periódicos |
| **Investigação** | Decisão cega ou tardia | Correlação incompleta entre *host*, rede e IAM | Logs centralizados, revisão de hipóteses[cite: 3] |

---
