# Projeto de decisão sobre infraestruturas
 
Mini projeto técnico do módulo de dispositivos de rede, endereçamento IP, conectividade, virtualização e serviços na nuvem. O objetivo é analisar alternativas tecnológicas e fundamentar uma recomendação com critérios técnicos, operacionais e de negócio.
 
---
 
## 1. Cenário e resumo executivo
 
### Cenário
 
A **MedData Solutions** tem cerca de 40 colaboradores, distribuídos entre as áreas administrativa, comercial e técnica. A empresa cresceu nos últimos anos e precisa modernizar parte da infraestrutura.
 
**Serviços usados hoje:**
- e-mail empresarial
- armazenamento de documentos
- videoconferências
- aplicações internas de gestão de clientes
- recursos compartilhados para as equipes
 
**Objetivos da direção:**
- melhorar a disponibilidade dos serviços
- facilitar o trabalho remoto
- preparar a infraestrutura para projetos futuros de crescimento
 
**Alternativas em discussão:**
1. **Infraestrutura local:** todos os serviços em servidores próprios, geridos pela equipe de TI.
2. **Nuvem:** migração total para plataformas e serviços de fornecedores especializados.
3. **Modelo híbrido:** alguns serviços ficam locais e outros vão para a nuvem.
 
 
### Resumo executivo
 
**Recomendação: modelo híbrido, implantado em fases.**
 
- **Vão para a nuvem (SaaS):** e-mail, armazenamento de documentos e videoconferência. São serviços padronizados, que se beneficiam do acesso remoto e da alta disponibilidade do fornecedor.
- **Ficam locais, em servidor virtualizado:** a aplicação interna de gestão de clientes e os recursos compartilhados, com cópias de segurança enviadas para a nuvem.
- **Conectividade:** dois links de internet de operadoras diferentes, firewall com VPN para o trabalho remoto e VPN site-to-site para ligar a rede local à nuvem.
 
**Por que:** equilibra disponibilidade e trabalho remoto (nuvem) com controle sobre as aplicações e dados dos clientes (local), sem exigir uma grande equipe de TI nem um investimento inicial muito alto, e deixa a empresa pronta para crescer.
 
 
### Premissas
 
O cenário não traz todos os dados, então a análise assume o seguinte:
 
- Não há valores de orçamento, por isso a comparação de custos é **qualitativa**.
- A empresa trata dados de clientes que pedem cuidado extra com segurança e privacidade (LGPD).
- Existe um único escritório principal.
- A equipe de TI é pequena.
- É possível contratar mais de um link de internet.
 
---
 
## 2. Análise comparativa das alternativas
 
Comparação entre infraestrutura **local**, **nuvem** e **híbrida** para a MedData Solutions (cerca de 40 colaboradores).
 
 
### Os três modelos
 
**Infraestrutura local (on-premises).** Servidores, armazenamento e equipamentos de rede ficam dentro da empresa. A equipe de TI instala, mantém, monitora e protege tudo.
 
**Nuvem.** Os serviços rodam em plataformas de um fornecedor especializado e são acessados pela internet. A empresa usa serviços prontos (e-mail, documentos, videoconferência) ou aluga infraestrutura virtual. O fornecedor cuida do hardware.
 
**Híbrido.** Combina os dois: alguns serviços permanecem na empresa e outros vão para a nuvem, ligados por conectividade segura.
 
 
### Modelos de serviço na nuvem (referência)
 
| Modelo | O que é | Exemplo no cenário |
|---|---|---|
| **SaaS** | Software pronto, usado pelo navegador | E-mail, documentos e videoconferência |
| **PaaS** | Plataforma para desenvolver e executar aplicações | Hospedar uma aplicação sem gerir o servidor |
| **IaaS** | Servidores, rede e armazenamento virtuais alugados | Rodar a aplicação de gestão de clientes numa máquina virtual na nuvem |
 
 
### Comparação por critério
 
| Critério | Local | Nuvem | Híbrido |
|---|---|---|---|
| **Investimento inicial** | Alto (servidores, armazenamento, rack, energia, refrigeração) | Baixo (pagamento por uso ou assinatura) | Médio (um servidor local menor mais assinaturas) |
| **Custo recorrente** | Menor, mas com manutenção, energia e pessoal | Contínuo e que cresce com o uso | Misto |
| **Controle sobre dados e sistemas** | Total | Parcial, depende do fornecedor | Alto nos sistemas que ficam locais |
| **Disponibilidade** | Depende da própria empresa (energia, hardware, redundância) | Alta, com redundância do fornecedor | Alta nos serviços de nuvem, a definir nos locais |
| **Escalabilidade** | Lenta e cara (comprar hardware) | Rápida (ajustar a assinatura ou os recursos) | Boa para os serviços em nuvem, limitada para os locais |
| **Trabalho remoto** | Exige VPN e boa configuração | Natural, acesso pela internet | Natural para a nuvem, VPN para o que é local |
| **Esforço de gestão da TI** | Alto | Menor para hardware, mas exige gerir contas, acessos e custos | Médio, com dois ambientes para gerir |
| **Dependência da internet** | Baixa para o uso interno | Alta: sem internet, sem serviço | Média: o que é local continua funcionando |
| **Segurança e conformidade** | Responsabilidade totalmente da empresa | Responsabilidade compartilhada com o fornecedor | Compartilhada, com atenção à ligação entre os ambientes |
| **Tempo de implantação** | Longo | Curto | Médio, em fases |
 
 
### Vantagens e desafios de cada modelo
 
#### Infraestrutura local
 
**Vantagens**
- controle total sobre dados, configurações e atualizações
- funciona dentro da empresa mesmo sem internet
- custo recorrente previsível
 
**Desafios**
- investimento inicial alto em equipamentos
- exige manutenção, monitoramento, backup e pessoal qualificado
- escalar significa comprar e instalar mais hardware
- disponibilidade e trabalho remoto exigem mais planejamento (redundância, VPN)
 
#### Nuvem
 
**Vantagens**
- acesso de qualquer lugar, ideal para trabalho remoto
- alta disponibilidade e redundância fornecidas pelo provedor
- escala rápida conforme o crescimento
- menos hardware e manutenção física
 
**Desafios**
- depende da internet e do fornecedor
- custos recorrentes que podem crescer sem controle
- é preciso configurar bem acessos e segurança
- menos controle sobre onde e como os dados são tratados
 
#### Híbrido
 
**Vantagens**
- cada serviço fica onde faz mais sentido
- mantém controle sobre sistemas e dados mais sensíveis
- aproveita a disponibilidade da nuvem para o que é colaborativo
- permite migrar aos poucos, sem uma mudança brusca
 
**Desafios**
- dois ambientes para gerir e documentar
- exige conectividade segura entre o local e a nuvem
- exige mais planejamento de identidades, acessos e segurança
 
 
### Papel da virtualização e da nuvem
 
- A **virtualização** permite rodar vários servidores virtuais num único servidor físico, usando um hipervisor. Reduz o número de equipamentos, facilita backups e a recuperação, e aproveita melhor o hardware. É importante tanto no local quanto na própria nuvem, que é construída sobre ela.
- A **nuvem** transforma infraestrutura em serviço: em vez de comprar e manter equipamentos, a empresa consome recursos conforme a necessidade.
 
 
### Conclusão da análise
 
- A **infraestrutura 100% local** dá controle, mas pede investimento e equipe que uma empresa de 40 pessoas em crescimento pode ter dificuldade em sustentar, e deixa o trabalho remoto e a disponibilidade mais trabalhosos.
- A **nuvem total** resolve disponibilidade e trabalho remoto, mas aumenta a dependência da internet e do fornecedor, e pode ser exagerada para aplicações internas e dados de clientes.
- O **modelo híbrido** é o que melhor atende aos três objetivos da direção, e a decisão completa está na seção **Recomendação**, mais abaixo.
 
---
 
## 3. Requisitos de rede e componentes tecnológicos
 
Componentes e dispositivos de rede necessários para cada alternativa, considerando cerca de 40 colaboradores em um escritório principal, com trabalho remoto.
 
 
### Dispositivos de rede e para que servem
 
| Dispositivo | Função |
|---|---|
| **Roteador** | Liga a rede local à internet e encaminha o tráfego entre redes diferentes |
| **Switch gerenciável** | Conecta os dispositivos da rede local e permite criar VLANs. Versões com PoE alimentam pontos de acesso e telefones pelo cabo de rede |
| **Firewall** | Filtra o tráfego entre a rede interna e a internet, aplica regras de segurança e pode terminar as VPNs |
| **Ponto de acesso Wi-Fi (AP)** | Fornece a rede sem fio para notebooks e celulares |
| **Servidor** | Executa serviços e aplicações. Pode ser físico ou virtualizado |
| **Armazenamento (NAS ou SAN)** | Guarda arquivos e backups |
| **No-break (UPS)** | Mantém os equipamentos ligados em quedas de energia |
| **Cabeamento estruturado e rack** | Organiza e liga fisicamente os equipamentos |
 
 
### Serviços de rede necessários em qualquer alternativa
 
| Serviço | Para que serve |
|---|---|
| **DHCP** | Distribui endereços IP automaticamente aos dispositivos |
| **DNS** | Traduz nomes (como o endereço do e-mail ou da aplicação) em endereços IP |
| **NAT** | Permite que os endereços privados da rede acessem a internet com um endereço público |
| **VPN** | Cria um túnel seguro para o trabalho remoto e para ligar redes (ex: escritório e nuvem) |
| **Wi-Fi com autenticação** | Acesso sem fio seguro, com rede separada para convidados |
 
 
### Segmentação e endereçamento IP (exemplo)
 
Separar a rede em **VLANs** reduz o impacto de problemas e melhora a segurança. Exemplo de plano de endereçamento privado, que serve de base para qualquer das alternativas:
 
| VLAN | Uso | Rede (exemplo) | Observação |
|---|---|---|---|
| 10 | Administrativo | 192.168.10.0/24 | Cabe até 254 dispositivos |
| 20 | Comercial | 192.168.20.0/24 | |
| 30 | Técnico | 192.168.30.0/24 | |
| 40 | Servidores | 192.168.40.0/24 | Endereços fixos, acesso restrito |
| 50 | Convidados | 192.168.50.0/24 | Só acesso à internet |
| 99 | Gestão de equipamentos | 192.168.99.0/24 | Administração de switches, APs e firewall |
 
O roteamento entre VLANs passa pelo firewall, que aplica as regras de quem pode falar com quem. Uma sub-rede /24 por área deixa folga para crescimento.
 
 
### Alternativa 1: infraestrutura local
 
| Componente | Quantidade e observações |
|---|---|
| Roteador e firewall | 1, de preferência com alta disponibilidade (2 em cluster) |
| Switches gerenciáveis | Core mais switches de acesso com PoE, conforme o número de pontos de rede |
| Pontos de acesso Wi-Fi | Cobertura de todo o escritório |
| Servidores | Mínimo de 2 hosts físicos, virtualizados, para e-mail, arquivos, videoconferência (ou serviço equivalente) e aplicações |
| Armazenamento | NAS ou SAN com redundância de discos |
| Backup | Backup local mais cópia externa (fora do escritório) |
| No-break e rack | Necessários, mais refrigeração da sala de servidores |
| Conectividade | Link de internet principal e idealmente um secundário |
| VPN | Servidor de VPN para acesso remoto dos colaboradores |
| Equipe | Administração de servidores, e-mail, backups e segurança |
 
**Observação:** é a alternativa com mais equipamentos e mais responsabilidade operacional.
 
 
### Alternativa 2: nuvem
 
| Componente | Quantidade e observações |
|---|---|
| Roteador e firewall | 1, de menor porte, para proteger o escritório |
| Switches e pontos de acesso | Apenas o necessário para a rede local e o Wi-Fi |
| Serviços de nuvem | E-mail, documentos e videoconferência como SaaS, aplicação de gestão em IaaS ou PaaS |
| Conectividade | **Crítica.** Dois links de internet de operadoras diferentes, com failover automático |
| Identidade e acesso | Gestão central de contas com MFA |
| Backup | Backup dos dados da nuvem, de preferência fora do fornecedor principal |
| VPN | Opcional para acessar recursos específicos |
| Equipe | Gestão de contas, custos, segurança e configuração dos serviços |
 
**Observação:** reduz muito o hardware local, mas a qualidade e a redundância da internet passam a ser o ponto mais crítico.
 
 
### Alternativa 3: híbrido (a recomendada)
 
| Componente | Quantidade e observações |
|---|---|
| Roteador e firewall | 1 firewall com VPN (cliente e site-to-site), idealmente com redundância |
| Switches gerenciáveis | Switches de acesso com PoE e VLANs |
| Pontos de acesso Wi-Fi | Cobertura do escritório, com rede de convidados separada |
| Servidor local | **1 host virtualizado**, com hipervisor, para a aplicação de gestão de clientes e recursos compartilhados |
| Armazenamento | NAS ou discos redundantes para os dados locais |
| Serviços de nuvem (SaaS) | E-mail, documentos e videoconferência |
| Backup | Backup local mais cópia automática na nuvem |
| Conectividade | **Dois links de internet** de operadoras diferentes, com failover |
| VPN | VPN de acesso remoto para colaboradores e VPN site-to-site entre o escritório e a nuvem |
| No-break | Para servidor, firewall, switch e roteador |
| Identidade e acesso | Contas centralizadas com MFA para todos os serviços |
| Equipe | Gestão de um servidor local, dos serviços de nuvem e da conectividade |
 
**Observação:** o servidor local é pequeno e virtualizado, o que reduz o hardware e facilita backup e recuperação. A nuvem cuida do que é colaborativo e exige alta disponibilidade.
 
 
### Comparação resumida de equipamentos
 
| Item | Local | Nuvem | Híbrido |
|---|---|---|---|
| Servidores físicos | 2 ou mais | Nenhum | 1 |
| Armazenamento local | Grande | Mínimo | Médio |
| Links de internet | 1 principal e 1 reserva | 2 (essencial) | 2 (essencial) |
| VPN | Acesso remoto | Opcional | Acesso remoto e site-to-site |
| Sala de servidores | Necessária | Desnecessária | Um rack pequeno |
| Dependência da internet | Baixa | Muito alta | Média |
 
---
 
## 4. Recomendação
 
### Decisão
 
**Adotar o modelo híbrido, implantado em fases.**
 
- **Nuvem (SaaS):** e-mail, armazenamento de documentos e videoconferência.
- **Local, em servidor virtualizado:** aplicação interna de gestão de clientes e recursos compartilhados.
- **Ligação entre os dois ambientes:** firewall com VPN de acesso remoto e VPN site-to-site, com dois links de internet.
- **Proteção dos dados:** backup local mais cópia automática na nuvem, e MFA em todas as contas.
 
 
### Visão geral da solução
 
```
 Colaboradores no escritório                    Colaboradores remotos
          |                                             |
      Wi-Fi / Switch (VLANs)                         VPN (acesso remoto)
          |                                             |
          +------------------> FIREWALL <---------------+
                                  |
                  Link 1 (operadora A)  +  Link 2 (operadora B)
                                  |
                              INTERNET
                       /                      \
          Nuvem (SaaS)                    Nuvem (backup)
   e-mail, documentos, videoconferência
 
   Servidor local virtualizado (VLAN de servidores)
   gestão de clientes + recursos compartilhados
   ---> cópia de segurança automática para a nuvem
```
 
 
### Fatores que sustentam a decisão
 
**1. Disponibilidade**
Os serviços que mais param o trabalho quando caem (e-mail, documentos, videoconferência) ficam num ambiente com redundância do fornecedor. Os dois links de internet reduzem o risco de ficar sem acesso a eles.
 
**2. Trabalho remoto**
Com os serviços colaborativos na nuvem, o acesso de casa é natural. Para o que fica local, a VPN dá acesso seguro, o que atende ao objetivo da direção.
 
**3. Controle sobre dados e aplicações**
A aplicação de gestão de clientes e os dados mais sensíveis ficam sob controle direto da empresa, o que facilita decisões sobre segurança, privacidade e conformidade. Se a nuvem fosse necessária no futuro, a migração pode ser planejada.
 
**4. Custo e investimento**
O investimento inicial é menor que o da infraestrutura totalmente local (um servidor em vez de vários) e evita pagar por nuvem aquilo que não precisa estar lá. O custo recorrente das assinaturas é previsível para 40 pessoas.
 
**5. Equipe e gestão**
A equipe de TI deixa de manter servidores de e-mail e documentos, tarefas que consomem muito tempo, e concentra-se em um servidor, na rede, na segurança e nos acessos.
 
**6. Escalabilidade**
Contratar mais licenças de SaaS para novos colaboradores é rápido. A virtualização no servidor local permite criar novas máquinas virtuais sem comprar equipamento a cada necessidade.
 
**7. Continuidade do negócio**
Se a internet cair, a aplicação de gestão e os arquivos locais continuam funcionando dentro do escritório. Se um servidor local falhar, o backup na nuvem permite recuperar.
 
 
### Por que não as outras alternativas
 
**Infraestrutura 100% local:** exigiria o maior investimento e a maior equipe, deixaria a disponibilidade e o trabalho remoto mais difíceis, e seria difícil de escalar com o crescimento da empresa.
 
**Nuvem total:** simplifica a gestão, mas aumenta a dependência da internet e do fornecedor, pode elevar os custos recorrentes e dá menos controle sobre a aplicação e os dados dos clientes. Pode ser uma etapa futura, não a primeira decisão.
 
 
### Riscos e como reduzi-los
 
| Risco | Medida |
|---|---|
| Queda da internet | Dois links de operadoras diferentes, com failover |
| Falha do servidor local | Virtualização com backups frequentes e cópia na nuvem, plano de recuperação testado |
| Acesso indevido a contas | MFA obrigatório e política de senhas |
| Custos de nuvem crescendo sem controle | Revisão mensal de licenças e consumo |
| Complexidade de dois ambientes | Documentação, inventário e responsáveis definidos |
| Falha na VPN | Monitoramento e uma configuração de acesso alternativa |
 
 
### Plano de implantação em fases
 
1. **Fase 1: base de rede.** Firewall, switches gerenciáveis com VLANs, Wi-Fi, segundo link de internet e VPN.
2. **Fase 2: colaboração na nuvem.** Migrar e-mail, documentos e videoconferência para SaaS, com contas centralizadas e MFA.
3. **Fase 3: servidor local virtualizado.** Instalar o host, mover a aplicação de gestão de clientes e os recursos compartilhados.
4. **Fase 4: backup e continuidade.** Backup local e na nuvem, teste de recuperação e documentação.
5. **Fase 5: revisão.** Avaliar o resultado após alguns meses e ajustar.
 
A evolução depois disso está na seção **Considerações futuras**.
 
---
 
## 5. Considerações futuras
 
Recomendações sobre crescimento, disponibilidade, gestão e evolução da infraestrutura híbrida da MedData Solutions.
 
 
### Crescimento
 
- **Planejar com folga.** O plano de endereçamento usa sub-redes /24 por área, então cada VLAN comporta muito mais dispositivos do que a empresa tem hoje. Se surgirem novas áreas, basta criar novas VLANs.
- **Escalar os serviços de nuvem.** Novos colaboradores entram com a compra de novas licenças, sem comprar equipamento.
- **Escalar o servidor local.** A virtualização permite criar novas máquinas virtuais. Se o host chegar perto do limite de processamento, memória ou disco, acrescentar outro host ou mover a carga para a nuvem.
- **Capacidade de rede.** Acompanhar o uso da banda dos links de internet e do Wi-Fi, e ampliar quando necessário.
- **Novos escritórios.** Se a empresa abrir novas unidades, usar VPN site-to-site para ligá-las à rede principal e à nuvem.
 
 
### Disponibilidade
 
- **Redundância de internet:** manter dois links de operadoras diferentes, com failover automático, e testá-los periodicamente.
- **Energia:** no-break para servidor, firewall, switch e roteador.
- **Backup:** seguir a regra 3-2-1: três cópias dos dados, em dois tipos de mídia diferentes, uma delas fora do escritório (na nuvem).
- **Plano de recuperação:** documentar como restaurar cada serviço e **testar a restauração** com regularidade. Backup que nunca foi testado não é garantia.
- **Alta disponibilidade do servidor:** se a aplicação de gestão se tornar crítica, considerar um segundo host ou replicar as máquinas virtuais para a nuvem.
- **Redundância de equipamentos críticos:** firewall em par, quando o orçamento permitir.
 
 
### Gestão
 
- **Monitoramento:** acompanhar disponibilidade dos links, uso de banda, estado dos equipamentos, espaço em disco e os registros (logs) de acesso, com alertas automáticos.
- **Inventário e documentação:** manter atualizados a lista de equipamentos, o diagrama de rede, o plano de endereçamento e as regras do firewall.
- **Atualizações:** rotina para atualizar firmware, sistemas operacionais e aplicações.
- **Gestão de identidades:** contas centralizadas, MFA obrigatório, revisão de acessos quando alguém entra, muda de área ou sai, e privilégio mínimo.
- **Gestão de custos:** revisar mensalmente licenças e consumo na nuvem para evitar gastos desnecessários.
- **Responsáveis:** definir quem cuida de cada parte (rede, servidor, contas, fornecedores).
 
 
### Segurança
 
- Treinamento dos colaboradores contra phishing e outras formas de engenharia social.
- Segmentação da rede por VLAN e regras de firewall que permitam só o tráfego necessário.
- Criptografia dos dados em trânsito (VPN) e dos backups.
- Revisão periódica das regras de acesso e dos registros.
- Atenção às exigências de proteção de dados (LGPD) em relação aos dados de clientes.
 
 
### Evolução da infraestrutura
 
- **Reavaliar a decisão periodicamente** (por exemplo, uma vez por ano): se a aplicação de gestão de clientes crescer ou o hardware envelhecer, migrá-la para a nuvem (IaaS ou PaaS) pode fazer sentido.
- **Aproveitar novos recursos** do fornecedor de nuvem conforme o negócio exigir.
- **Renovação de hardware:** planejar a troca do servidor e dos equipamentos de rede no fim da vida útil.
- **Automação:** com o tempo, automatizar backups, provisionamento de máquinas virtuais e aplicação de atualizações.
- **Modernização do acesso remoto:** avaliar modelos em que o acesso a cada aplicação é verificado individualmente, em vez de dar acesso amplo à rede após a VPN.
 
 
### Indicadores para acompanhar a evolução
 
| Indicador | Para que serve |
|---|---|
| Disponibilidade dos serviços (%) | Medir se o objetivo de maior disponibilidade foi alcançado |
| Tempo de recuperação em testes de backup | Verificar se o plano de continuidade funciona |
| Uso de banda dos links | Saber quando ampliar a conectividade |
| Utilização do servidor local (CPU, memória, disco) | Planejar a expansão |
| Custo mensal de nuvem e licenças | Controlar gastos |
| Chamados de TI por mês | Avaliar o esforço de gestão e a satisfação dos usuários |
 