# Estudo de Caso 2: ataque de engenharia social à MGM Resorts
 
Atividade final do módulo de cibersegurança. O objetivo é analisar um incidente real e relacionar com os conceitos do módulo: autenticação, ameaças e vulnerabilidades, monitoramento, resposta a incidentes, controles de segurança, impacto operacional e erro humano.
 
**Caso:** ataque à MGM Resorts International, uma das maiores redes de hotéis e cassinos do mundo (Las Vegas, setembro de 2023).
 
---
 
## 1. O que aconteceu
 
Em setembro de 2023, a MGM Resorts começou a registrar falhas em vários sistemas de suas propriedades em Las Vegas. No início, pareciam problemas técnicos comuns, mas a situação piorou em poucas horas: hóspedes tiveram problemas com chaves digitais, reservas e pagamentos, algumas máquinas caça-níqueis pararam de funcionar, e houve falhas em caixas eletrônicos e em plataformas internas dos funcionários.
 
As equipes de TI e segurança identificaram atividades incomuns: acessos suspeitos a contas corporativas, comportamentos anômalos em sistemas internos e ações fora do horário habitual, vindas de locais inesperados. A investigação mostrou que os invasores já tinham acesso à infraestrutura antes das interrupções começarem.
 
Segundo relatos, o grupo responsável (conhecido como **Scattered Spider**, associado ao ransomware **ALPHV/BlackCat**) coletou informações públicas sobre funcionários e sobre a estrutura da empresa, e depois entrou em contato com o suporte técnico para conseguir acesso. A técnica usada foi **engenharia social**, na forma de **vishing** (phishing por voz): uma ligação em que o atacante se passa por um funcionário.
 
A empresa precisou conter o incidente e manter hotéis e cassinos funcionando ao mesmo tempo. Isso envolveu investigação técnica, análise de atividades suspeitas, contenção, continuidade operacional, recuperação de serviços e comunicação interna.
 
---
 
## 2. Qual vulnerabilidade foi explorada
 
- **Ameaça:** um grupo criminoso organizado, usando engenharia social e ransomware.
- **Vulnerabilidade principal:** a verificação de identidade fraca no suporte técnico. O atacante conseguiu convencer o atendimento a liberar acesso sem confirmar de fato quem estava ligando.
- **Houve erro humano?** Sim. Alguém foi enganado e concedeu acesso. Mas foi também uma **falha de processo**: um bom procedimento de verificação teria protegido o funcionário de cometer esse erro.
- **Defesa em profundidade:** o caso mostra o que acontece quando faltam camadas. Passada a primeira barreira (o suporte), os invasores encontraram poucos obstáculos dentro da rede.
 
---
 
## 3. Qual foi o impacto
 
- **Operacional:** caça-níqueis parados, chaves digitais com falha, problemas em reservas, pagamentos e caixas eletrônicos, e plataformas internas fora do ar. Um incidente digital afetou diretamente a operação física de hotéis e cassinos.
- **Financeiro:** a MGM estimou cerca de US$ 100 milhões em impacto.
- **Dados:** informações pessoais de clientes foram expostas.
- **Organizacional:** as equipes tiveram que investigar, conter e recuperar sistemas enquanto mantinham os serviços funcionando.
 
---
 
## 4. Controles de segurança que faltaram ou poderiam ser melhorados
 
- **MFA (autenticação multifator):** exige dois ou mais fatores de **categorias diferentes**: o que você sabe (senha), o que você tem (celular, token) e o que você é (biometria). É uma forma de defesa em profundidade em menor escala: se a senha for roubada, o acesso não é liberado só com ela. No caso, uma ressalva importante: o MFA só protege se o suporte não puder resetá-lo sem verificar a pessoa de verdade.
- **Verificação de identidade rigorosa no suporte técnico**, principalmente para resets de senha e de MFA.
- **Treinamento contra engenharia social** para atendentes e funcionários.
- **Privilégio mínimo:** contas com acesso apenas ao que precisam.
- **Segmentação da rede**, para limitar a movimentação dos invasores dentro da infraestrutura.
 
---
 
## 5. Monitoramento e SOC
 
**Alertas que um SOC (Centro de Operações de Segurança) poderia identificar neste caso:**
- logins em horários e locais incomuns
- resets de senha ou de MFA em contas privilegiadas
- criação de contas novas
- acesso a muitos sistemas de uma vez
- grande volume de dados saindo da rede
 
**O que um analista júnior poderia fazer:** monitorar os alertas, fazer a **triagem** (confirmar se é um alerta real ou um falso positivo), documentar e **escalar** para a equipe de resposta a incidentes, que faz a investigação e a contenção.
 
---
 
## 6. Relação com os tópicos do módulo
 
**Fundamentos de redes**
- Dependiam da rede: cadastro e informações dos hóspedes, reservas, pagamentos, chaves digitais, caça-níqueis, caixas eletrônicos e plataformas internas dos funcionários.
- O **modelo OSI** é um modelo de referência de 7 camadas que descreve, passo a passo, o que acontece dentro de uma rede (na prática usamos o modelo TCP/IP).
- Camadas mais relacionadas ao incidente: **camada 7 (Aplicação)**, onde estão os sistemas e o login, e **camada 5 (Sessão)**, ligada às sessões autenticadas dos usuários.
 
**AAA (Autenticação, Autorização e Auditoria)**
- **Autenticação:** quem é você? **Autorização:** o que você pode fazer no sistema? **Auditoria:** o que você fez no sistema? Com isso, o acesso é controlado e registrado.
- No caso, a **autenticação** foi o ponto quebrado (credenciais obtidas por engenharia social), e a **auditoria** (registros de atividade) ajudou a investigar o incidente.
 
**IDS/IPS**
- O **IDS** detecta e avisa. O **IPS** detecta e também bloqueia. Os dois analisam o tráfego da rede.
- Atividades suspeitas que poderiam ser detectadas: tráfego anormal entre sistemas internos (movimentação dentro da rede), grande volume de dados saindo da rede, comunicação com servidores externos suspeitos e arquivos sendo alterados em massa, típicos de ransomware.
- Limitação: quem entra com credencial válida parece um usuário normal, então o IDS/IPS percebe mais o que acontece depois do login do que o login em si.
 
---
 
## 7. Principais aprendizados
 
1. **Pessoas e processos fazem parte da segurança.** A tecnologia da MGM estava lá, mas o ponto de entrada foi uma conversa por telefone.
2. **Uma única barreira não basta.** Defesa em profundidade, com MFA, verificação de identidade, privilégio mínimo e segmentação, reduz o estrago quando uma camada falha.
3. **Detectar cedo muda o resultado.** Monitoramento e triagem rápida permitem acionar a resposta a incidentes antes que o impacto cresça.
4. **Cibersegurança é trabalho em equipe.** Suporte, SOC, resposta a incidentes, infraestrutura e áreas executivas atuaram juntos.
 
---
 
## 8. Referências
 
- Netwrix: https://netwrix.com/pt/resources/blog/mgm-cyber-attack/
- Tecnoblog: https://tecnoblog.net/noticias/ataque-de-ransomware-deixa-rede-de-hoteis-e-cassinos-de-las-vegas-sem-sistema/
- Bloomberg Línea: https://www.bloomberglinea.com.br/internacional/ciberataque-a-mgm-resorts-paralisa-maquinas-de-cassino-e-entradas-em-hoteis/
- Convergência Digital: https://convergenciadigital.com.br/seguranca/mgm-resorts-assume-prejuizo-der-500-milhoes-com-ataque-cibernetico/
- Security Leaders: https://securityleaders.com.br/mgm-resorts-calcula-perdas-de-us-100-milhoes-devido-a-vazamento-de-dados/
- Vídeo complementar: https://www.youtube.com/watch?v=qdkTaPQFhwc