# Introdução à Cibersegurança
 
Mini-projeto de encerramento do módulo "Explorar o mundo real da cibersegurança". O objetivo é relacionar os conceitos vistos nas primeiras microaprendizagens com um caso real, sem análise técnica avançada, focando em contexto, vocabulário e no funcionamento do ambiente profissional da área.
 
**Caso escolhido:** ataques aos sistemas de refrigeração de supermercados europeus (outubro e novembro de 2026).
 
---
 
## 1. O que aconteceu
 
O caso aconteceu em duas ondas.
 
**Primeira onda (França, outubro de 2026).** Segundo a polícia francesa, hackers assumiram o controle de unidades de refrigeração em centenas de supermercados e elevaram as temperaturas a até 50°C, provocando incêndios e perda de alimentos. O governo francês estimou cerca de 700 lojas atingidas. A Intermarché relatou cerca de 150 unidades com refrigeradores a 50°C por seis horas, e a Carrefour informou 80 supermercados afetados. Segundo a Associated Press, o ataque parece ter explorado sistemas antigos de refrigeração.
 
**Segunda onda (2 de novembro de 2026).** Poucas semanas depois, incidentes parecidos aconteceram durante a madrugada em vários países europeus:
 
- **Bélgica e Luxemburgo:** dezenas de lojas da Delhaize (cerca de 40 na Bélgica), cinco lojas Spar operadas pelo Grupo Colruyt e cerca de 15 das mais de 700 lojas da Carrefour na Bélgica. Uma loja da IKEA em Mons também foi afetada.
- **Suécia:** lojas das redes ICA e Coop (seis unidades da Coop). Uma loja ICA em Sjöbo relatou equipamentos ajustados para 50°C.
- **Estônia:** uma unidade da rede Selver foi afetada. A empresa de tecnologia Kitman Coldtech informou que os invasores acessaram o computador que controlava a refrigeração.
- Algumas fontes também citam Irlanda (13 lojas SuperValu) e Países Baixos (17 estabelecimentos). Por isso, o número de países varia conforme a matéria, e aqui uso "ao menos quatro".
 
Na Bélgica, o CEO da Sabcobel, empresa que opera os sistemas de refrigeração da Delhaize, explicou que os evaporadores foram colocados em modo de degelo.
 
---
 
## 2. Como afetou as organizações
 
**Operacional**
- A Delhaize informou que a oferta de produtos frescos e congelados foi temporariamente reduzida, mas que centros de distribuição e entregas continuaram normais.
- Alguns gerentes recorreram a caminhões refrigerados para tentar proteger os alimentos.
- Em uma loja ICA de Estocolmo, a invasão ocorreu às 2h e só foi notada às 5h30. Uma loja ICA relatou depois que já havia reaberto.
 
**Financeiro**
- O gerente de uma loja Delhaize em Hoeilaart estimou cerca de 100 mil euros em produtos perdidos. É a estimativa de uma loja, não o prejuízo total.
 
**Segurança alimentar e confiança**
- Alimentos que perderam as condições de armazenamento foram descartados, e clientes encontraram refrigeradores vazios ou avisos de equipamentos fora de serviço.
- Na primeira onda (França), houve também incêndios.
 
**Contraste importante:** na Estônia, a empresa de refrigeração conteve a intrusão em poucos minutos, sem danos significativos. Em Estocolmo, com o ataque notado só horas depois, o gerente disse que tudo foi destruído. Mesma ameaça, resultados muito diferentes, e a diferença foi o tempo de detecção.
 
---
 
## 3. Por que a cibersegurança é tão importante hoje
 
Vivemos num mundo dependente de tecnologia. Nossos dados estão ligados a muitas empresas e organizações estatais, então proteger esses sistemas é também proteger as pessoas. Em casos mais graves, como hospitais e órgãos governamentais, um ataque pode até colocar a vida de civis em risco. Este caso mostra bem isso: um ataque digital teve efeito físico, com comida estragada e, na França, incêndios.
 
---
 
## 4. Termos técnicos
 
| Termo | Como aparece no caso |
|---|---|
| **Acesso não autorizado / intrusão** | Os invasores assumiram o controle remoto dos equipamentos e alteraram as temperaturas. |
| **Vulnerabilidade** | Na França, o ataque parece ter explorado sistemas antigos. Sistemas sem atualização são um exemplo clássico. |
| **Atualização / correção (patch)** | A autoridade sueca reforçou a importância de atualizar sistemas e corrigir brechas. |
| **Ameaça** | Atacantes ainda não identificados, capazes de manipular equipamentos remotamente. |
| **Risco** | A possibilidade de perdas (alimentos, dinheiro, confiança) quando sistemas de controle podem ser acessados remotamente por quem não deveria. |
| **Monitoramento e detecção** | Em Estocolmo, a detecção demorou cerca de três horas e meia. |
| **Resposta a incidentes / contenção** | Na Estônia, a empresa de refrigeração interrompeu a intrusão em poucos minutos. |
| **Mitigação** | Reduzir a gravidade do impacto. A contenção rápida na Estônia reduziu o dano a quase nada. |
| **Gerenciamento de crise** | Decisões e comunicação das empresas durante o incidente (porta-vozes, reposição de produtos). |
 
---
 
## 5. Profissionais que provavelmente estiveram envolvidos
 
- **Resposta a incidentes:** as empresas de refrigeração (Sabcobel na Bélgica, Kitman Coldtech na Estônia) investigaram o que aconteceu e, na Estônia, contiveram a intrusão. São empresas terceirizadas, um achado interessante do caso.
- **Infraestrutura e técnicos de refrigeração:** restabeleceram os equipamentos e a operação.
- **Operacional e logística:** gerentes de loja decidiram o que fazer com os alimentos, e alguns acionaram caminhões refrigerados.
- **Áreas executivas:** coordenaram decisões da crise e a comunicação com a imprensa e os clientes.
- **Estado e investigação:** o Centro Nacional de Cibersegurança da Suécia investigou vários incidentes ao mesmo tempo, e na Bélgica o Ministério Público abriu uma investigação criminal. Aqui entram investigadores e perícia forense digital.
 
Conclusão: cibersegurança não é só "pirataria informática". É um ambiente grande em que áreas técnicas, operacionais, executivas e do Estado trabalham juntas.
 
---
 
## 6. Referências
 
- Exame: https://exame.com/tecnologia/freezers-a-50c-nova-onda-de-ataques-hacker-atinge-supermercados-de-quatro-paises/
- CNN Brasil (Reuters): https://www.cnnbrasil.com.br/internacional/hackers-fazem-novo-ataque-contra-geladeiras-de-supermercados-na-europa/
- Tecnoblog: https://tecnoblog.net/noticias/hackers-sabotam-freezers-de-supermercados-europeus
- Al Jazeera: https://aljazeera.com/news/2026/11/3/very-cold-war-whos-attacking-europes-supermarket-freezers
- INCIBE (centro espanhol de cibersegurança): https://www.incibe.es/index.php/en/incibe-cert/publications/cybersecurity-highlights/cyber-incidents-affect-supermarket-refrigeration-systems-across-several
- G1 (primeira onda, na França): https://g1.globo.com/tecnologia/ciberseguranca/noticia/2026/10/12/hackers-invadem-geladeiras-de-supermercados-na-franca-elevam-temperatura-a-50c-e-provocam-incendios.ghtml
- Estadão Conteúdo / Associated Press (O Liberal): https://www.oliberal.com/mundo/supermercados-de-paises-europeus-sao-atingidos-por-aparentes-ataques-ciberneticos-1.1189592
- Kyiv Post: https://www.kyivpost.com/post/88939
- Ara (em inglês): https://en.ara.cat/international/cyberattack-spoils-the-food-of-dozens-of-supermarkets-in-belgium-and-sweden_1_5897504.html
 