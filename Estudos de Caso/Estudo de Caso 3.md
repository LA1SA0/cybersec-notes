# Análise de incidente: Tripledobleu Inc.
 
Mini projeto técnico do módulo de cibersegurança. Neste trabalho assumo o papel de **analista júnior do SOC** da Tripledobleu Inc. e faço uma análise básica de um incidente, usando apenas os conceitos vistos no módulo: ameaças, vulnerabilidades, phishing, autenticação, MFA, controle de acesso, redes, protocolos, DNS, modelo OSI, IDS/IPS, monitoramento, logs, alertas, segmentação e resposta inicial a incidentes.
 
---
 
## 1. Contexto da empresa
 
A Tripledobleu Inc. é uma empresa internacional de serviços financeiros e plataformas digitais empresariais, com operações no México, na Colômbia e nos Estados Unidos. Trabalha em modelo híbrido: centenas de funcionários usam a **VPN corporativa** todos os dias para acessar servidores, aplicações financeiras, armazenamento compartilhado e plataformas de clientes corporativos.
 
Nos meses anteriores, a empresa acelerou a digitalização (serviços em nuvem, mais acessos remotos). A área de segurança já havia registrado fraquezas internas:
 
- usuários com senhas fracas
- MFA ainda não obrigatório para todas as contas
- servidores internos legados com configurações antigas
- alertas de baixo e médio nível acumulados no SOC, sem revisão completa, por sobrecarga operacional
 
---
 
## 2. Resumo do incidente
 
Uma funcionária do financeiro foi vítima de **phishing** e entregou suas credenciais. Dois dias depois, um atacante usou essas credenciais para entrar na VPN, sem MFA, fez reconhecimento da rede, passou por vários servidores e **extraiu grandes volumes de dados** de um servidor financeiro para armazenamento externo na nuvem. Para conter o ataque, a empresa precisou isolar servidores e desconectar sistemas, o que afetou a operação.
 
---
 
## 3. Linha do tempo
 
| Quando | O que aconteceu | Fase do ataque |
|---|---|---|
| 2 dias antes | Valentina Ruiz recebe um e-mail que parece ser da TI, pedindo para revalidar as credenciais num domínio parecido com o portal do Microsoft 365. Ela digita usuário e senha e não reporta. | Acesso inicial (phishing e roubo de credenciais) |
| 2h07 | O SIEM gera alertas de várias tentativas de login malsucedidas na conta dela, vindas de um IP de outro país, fora do horário de trabalho. | Tentativa de acesso |
| 2h14 (7 min depois) | Login bem-sucedido na VPN, do mesmo IP, usando apenas senha. A conta não tinha MFA. | Acesso obtido |
| Em seguida | Consultas DNS internas a servidores que não fazem parte da rotina dela. | Reconhecimento |
| Em seguida | O IDS gera alertas de alta severidade: varredura de portas e enumeração SMB em diferentes segmentos da rede. | Reconhecimento |
| Em seguida | Tentativas de autenticação em servidores de RH, armazenamento compartilhado e plataformas financeiras. Algumas falham, outras funcionam. | Movimentação lateral |
| Minutos depois | No servidor FINSRV-04, o SIEM correlaciona compactação massiva de arquivos e tráfego de saída incomum para armazenamento externo na nuvem. | Exfiltração de dados |
| Depois | A equipe começa a conter: sistemas financeiros são desconectados e servidores críticos são isolados. | Resposta e impacto |
 
---
 
## 4. Interpretação dos eventos
 
O caso descreve logs e alertas, e abaixo interpreto o que cada evento informa à investigação.
 
| Evento | O que informa | Por que é suspeito |
|---|---|---|
| Várias falhas de login seguidas (SIEM) | Alguém tentou entrar na conta várias vezes | Sequência de falhas, IP estrangeiro e fora do horário. Indica **força bruta ou teste de credenciais** (interpretação) |
| Login bem-sucedido do mesmo IP, 7 min depois | O acesso deu certo após as falhas | Sucesso logo depois de várias falhas, do mesmo IP, é um padrão típico de conta comprometida |
| Autenticação só por senha | A conta não tinha MFA | Se tivesse MFA, a senha roubada sozinha não bastaria |
| Consultas DNS a servidores incomuns | A conta passou a procurar servidores fora da rotina | Comportamento diferente do normal da usuária (reconhecimento) |
| Alertas do IDS: varredura de portas e enumeração SMB | Alguém procurou serviços e compartilhamentos na rede | Uma analista financeira não faz isso. É mapeamento da rede |
| Tentativas de login em RH, armazenamento e financeiro | A conta tentou acessar vários sistemas | Acesso a muitos recursos fora do perfil normal |
| Compactação em massa e saída de dados no FINSRV-04 | Os dados foram preparados e enviados para fora | Volume muito acima do normal e destino externo, indica **exfiltração** |
 
---
 
## 5. O que foi atividade suspeita e por que
 
A atividade é suspeita porque:
 
- os acessos ocorreram **fora do horário de trabalho** habitual
- o endereço **IP vinha de outro país**
- houve **múltiplas tentativas consecutivas de autenticação malsucedida**, seguidas de sucesso
- a conta passou a acessar **recursos que não fazem parte do seu trabalho**
- houve **varredura da rede** e **saída anormal de dados**
 
Isso aponta para **roubo de credenciais, força bruta ou tentativa de acesso não autorizado**, e depois para movimentação lateral e exfiltração.
 
---
 
## 6. Ameaças, vulnerabilidades e engenharia social
 
**Ameaça:** um atacante externo, usando credenciais roubadas, com objetivo de obter acesso e extrair dados financeiros.
 
**Engenharia social (phishing):** o e-mail imitava um aviso da TI, pedia uma "atualização obrigatória" de acesso remoto e levava a um domínio visualmente parecido com o portal legítimo do Microsoft 365. Criou urgência e parecia legítimo. A usuária também **não reportou** o e-mail, porque achou que era rotina.
 
**Vulnerabilidades e fraquezas que facilitaram o ataque:**
 
- **MFA não obrigatório:** a conta comprometida não tinha. É a falta de uma camada de **defesa em profundidade**.
- **Senhas fracas** em parte dos usuários
- **Sistemas legados** com configurações antigas
- **Permissões excessivas e grupos administrativos mal segmentados**: contas com acesso a mais recursos do que precisavam
- **Falta de segmentação**: o atacante conseguiu circular por diferentes segmentos da rede
- **Alertas acumulados sem revisão:** o SOC estava sobrecarregado, e a analista de plantão chegou a considerar que podia ser um falso positivo
- **Erro humano:** a funcionária caiu no phishing e não reportou
 
---
 
## 7. Sinais que poderiam ter alertado o SOC antes
 
1. **E-mail de phishing** (dois dias antes): um filtro de e-mail ou um canal fácil para reportar poderia ter barrado o ataque no início.
2. **2h07, falhas consecutivas de IP estrangeiro fora do horário:** sinal forte e que merecia prioridade.
3. **Login com sucesso depois das falhas, do mesmo IP, sem MFA:** é o ponto em que o acesso se confirma.
4. **Consultas DNS fora do padrão** da usuária.
5. **Alertas do IDS** de varredura de portas e enumeração SMB, de alta severidade.
6. **Autenticações em vários servidores** que a conta nunca usava.
7. **Saída de dados no FINSRV-04**, bem acima do normal.
 
Quanto mais cedo qualquer um desses sinais fosse tratado, menor o impacto. O ponto 2 era o melhor momento para agir.
 
---
 
## 8. Controles de segurança
 
**Presentes:**
- SIEM, que gerou alertas e correlacionou eventos
- IDS, que detectou varredura e enumeração
- SOC, com analista de plantão
- VPN corporativa
- Registro de logs
- MFA, apenas em parte das contas
 
**Que faltaram ou poderiam ser melhores:**
- **MFA obrigatório** em todas as contas, principalmente nas de acesso remoto
- **Controle de acesso com AAA** mais rígido: **autenticação** (quem é você), **autorização** (o que você pode fazer) e **auditoria** (o que você fez)
- **Privilégio mínimo**: cada conta com acesso só ao necessário
- **Segmentação da rede**, para limitar a movimentação do atacante
- **Atualização ou substituição dos sistemas legados**
- **Política de senhas fortes**
- **Treinamento contra phishing** e canal para reportar e-mails suspeitos
- **Filtro de e-mail** para domínios parecidos com os legítimos
- **Gestão dos alertas acumulados**, com priorização
- **Bloqueio ou alerta** para logins vindos de países fora do padrão
 
---
 
## 9. Ações iniciais para conter o incidente
 
Como analista júnior, as primeiras ações seriam:
 
1. **Escalar imediatamente** para a equipe de resposta a incidentes e o responsável do SOC.
2. **Desativar a conta** da Valentina e **encerrar a sessão de VPN** ativa.
3. **Bloquear o endereço IP** de origem.
4. **Isolar o FINSRV-04** e os servidores com atividade suspeita.
5. **Preservar logs e evidências** para a investigação.
6. **Redefinir as credenciais** e exigir MFA na conta afetada.
7. **Verificar outros funcionários** que receberam o mesmo e-mail e bloquear o domínio falso.
8. **Informar a diretoria**, que precisa decidir sobre comunicação e impacto nos clientes.
 
---
 
## 10. Relação com os conceitos do módulo
 
| Conceito | Como aparece no caso |
|---|---|
| **Redes e protocolos** | VPN para acesso remoto, DNS para resolver nomes e SMB para compartilhamento de arquivos |
| **Endereços IP** | O IP de outro país foi um dos principais indícios de acesso suspeito |
| **DNS** | Consultas a servidores internos fora da rotina mostraram reconhecimento |
| **Modelo OSI** | IP na camada 3 (rede), portas TCP/UDP na camada 4 (transporte, alvo da varredura de portas), DNS, SMB e autenticação na camada 7 (aplicação) |
| **Autenticação e MFA** | O login só com senha permitiu o acesso. Com MFA, a senha roubada não bastaria |
| **Controle de acesso e AAA** | Permissões excessivas deixaram a conta acessar mais do que devia |
| **IDS/IPS** | O IDS detectou e alertou. Um IPS poderia ter bloqueado a varredura |
| **Monitoramento, logs e alertas** | O SIEM correlacionou os eventos e permitiu reconstruir o ataque |
| **Segmentação** | Rede mal segmentada facilitou a movimentação lateral |
| **Resposta inicial a incidentes** | Isolamento de servidores, desconexão de sistemas, escalonamento |
 
---
 
## 11. Impacto e risco para a empresa
 
**Impacto operacional:**
- sistemas financeiros desconectados temporariamente
- equipes administrativas sem acesso a relatórios internos
- processos automatizados de pagamentos e análises financeiras falhando
- servidores críticos isolados pela TI
 
**Risco para o negócio:**
- possível exposição de dados de **clientes corporativos**, operações financeiras e documentos internos
- a exfiltração confirmada foi no FINSRV-04, um dos servidores financeiros mais importantes
- por ser uma empresa de serviços financeiros, perda de confiança dos clientes e possíveis consequências regulatórias e financeiras
 
O incidente foi grave porque o atacante conseguiu entrar, mapear a rede e extrair dados de um sistema crítico, tudo isso a partir de uma única credencial roubada.
 
---
 
## 12. Aprendizados
 
1. **Uma credencial roubada pode abrir a empresa inteira** quando faltam camadas de proteção. MFA e privilégio mínimo reduziriam muito o estrago.
2. **Phishing continua sendo uma porta de entrada eficaz.** Treinamento e um canal simples para reportar fazem diferença.
3. **Detectar cedo muda o resultado.** Houve sinais claros desde as 2h07, e o backlog de alertas atrapalhou a resposta.
4. **Sistemas legados e redes sem segmentação ampliam o impacto** de qualquer invasão.
5. **Logs, SIEM e IDS funcionam melhor com pessoas e processos.** A tecnologia já estava lá, e o desafio foi priorizar e agir.