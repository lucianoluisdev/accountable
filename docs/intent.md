# Intenção: o MVP do Accountable

## Problema

Uma pequena empresa controla seus clientes e vendas em planilhas, caixas de entrada e na cabeça das pessoas. Ninguém consegue ver de relance com quais empresas negociamos, quem são nossos contatos, o que está no funil de vendas, o que aconteceu por último com um cliente ou o que precisa ser feito em seguida.

## Resultado proposto

O Accountable é um sistema de gestão empresarial: um CRM de vendas que vai crescer até virar um Business OS completo, incluindo ERP. Esta primeira versão, o MVP, é um CRM de vendas completo para uma pessoa, rodando no próprio computador dela. Pense nele como um Salesforce privado que faz muito bem o essencial do dia a dia de CRM. Ele deve parecer nítido, moderno e profissional, e ser um prazer de usar.

### Cinco seções

- **Dashboard**, a página inicial: como estão as vendas de relance. Negócios ganhos e receita ganha mês a mês, o pipeline aberto e sua receita esperada (o valor de cada negócio multiplicado pela probabilidade de fechamento), um funil de vendas mostrando quanto valor chega a cada etapa, atividades recentes e os follow-ups que estão próximos ou atrasados. Deve ser visualmente impressionante, com pelo menos um gráfico de linhas, um gráfico de barras e um visual do pipeline. Quais números cada um mostra, e como, fica a critério do designer.
- **Organizations**: as empresas com as quais fazemos negócios. Abra uma para ver seus contatos e negócios.
- **Contacts**: as pessoas com as quais lidamos, incluindo leads e clientes, com um filtro por status. Abra uma para ver sua organização e uma linha do tempo de tudo o que aconteceu com ela.
- **Deals**: as vendas em potencial, com etapa, valor e data de fechamento de cada uma. Abra uma para ver seus detalhes e sua linha do tempo. Um negócio que ainda está aberto após a data prevista de fechamento se destaca, na tabela e no cartão do pipeline.
- **Pipeline**: os negócios como cartões em um quadro, uma coluna por etapa. Arraste um cartão para outra coluna para mudar a etapa do negócio, ou dentro de uma coluna para mudar sua posição; um cartão pode ser solto em qualquer lugar de uma coluna e permanece onde foi solto. Um novo negócio pode ser adicionado direto em uma coluna, nessa etapa. O quadro mostra o valor total e a receita esperada dos negócios ainda abertos, cada coluna mostra os seus, e os números mudam assim que um cartão se move.

Toda tabela tem uma caixa de busca, colunas que podem ser ordenadas clicando nos cabeçalhos, uma forma de adicionar um novo registro, e editar e excluir em cada linha. É assim que adicionamos um novo negócio, um novo lead ou um novo cliente. Excluir pergunta antes e diz o que vai acontecer com os registros vinculados ao que está sendo excluído.

A partir de qualquer contato ou negócio você pode registrar uma atividade (uma nota, ligação ou e-mail) e dar a ela uma data de follow-up. Um follow-up aparece no dashboard como uma tarefa até ser marcado como concluído. Atividades também podem ser editadas e excluídas. Quando um negócio muda para outra etapa, incluindo Ganho ou Perdido, uma entrada como "Moved from Proposal to Negotiation" aparece automaticamente na linha do tempo dele e nas atividades recentes do dashboard.

### Quatro tipos de registro

- **Organization**: uma empresa com a qual fazemos negócios. Nome, site, setor e anotações. Uma organização tem vários contatos e vários negócios.
- **Contact**: uma pessoa com a qual lidamos. Nome, e-mail, telefone, cargo, a organização à qual pertence e um status (lead, qualified ou customer). Um lead é um contato com status lead, então não há uma lista separada de leads.
- **Deal**: uma venda em potencial. Nome, a organização e o contato principal com quem está, sua etapa (New, Qualified, Proposal, Negotiation, Won ou Lost), seu valor em dólares americanos, sua probabilidade de fechamento e sua data prevista ou real de fechamento. Cada etapa tem uma probabilidade usual de fechamento, e um negócio assume a probabilidade da nova etapa quando muda; uma probabilidade definida manualmente é mantida até a etapa mudar.
- **Activity**: algo que aconteceu, ou precisa acontecer, com um contato ou negócio. Tipo (note, call ou email), o contato ou negócio ao qual se relaciona, uma descrição e quando aconteceu, e opcionalmente uma data de follow-up e se está concluída.

### Dados de exemplo

O Accountable vem com dados de exemplo realistas, para que cada tela pareça viva na primeira vez que inicia: organizações em vários setores, contatos em todos os status, negócios em todas as etapas (incluindo negócios ganhos e perdidos nos últimos meses, negócios previstos para fechar nos próximos meses e alguns atrasados), e atividades com alguns follow-ups vencendo em breve e outros atrasados.

### Aparência

O visual segue as diretrizes de marca do Accountable, que têm prioridade sobre qualquer orientação geral de design. O MVP é em modo claro, projetado para tela de notebook ou desktop.

## Usuários e sistemas afetados

- Um vendedor, usando o Accountable no próprio computador todos os dias. O restante da equipe de vendas entra depois.
- Nenhum outro sistema está envolvido ainda.

## Restrições

- A tecnologia em `docs/TECH_STACK.md`.
- Roda localmente com um comando documentado que funciona em Mac, Linux e Windows, e não precisa de conexão com a internet para usar.
- Toda alteração é mantida: continua lá após atualizar o navegador, e toda vez que o app inicia mostra todas as alterações feitas antes.
- Um comando documentado redefine os dados para os dados de exemplo, para começar tudo de novo do zero.
- Não está no MVP: login, contas de usuário ou vários usuários; modo escuro ou layout para celulares; recursos de IA; integrações de e-mail, calendário ou telefone; moedas diferentes de dólares americanos; relatórios além do dashboard; tags ou campos personalizados; alterar as etapas do pipeline; importar ou exportar dados.

## Critérios de sucesso

1. Alguém sem conhecimento técnico consegue iniciar o Accountable com o comando documentado, abrir no navegador e cair no dashboard, com dados de exemplo em todas as telas.
2. Organizations, contacts (leads, qualified contacts e customers) e deals podem cada um ser adicionados, encontrados por busca, ordenados, editados e excluídos a partir de suas tabelas, e toda alteração continua lá após um refresh e após reiniciar. Excluir pergunta antes. O comando de reset traz de volta os dados de exemplo.
3. Contacts podem ser filtrados por status, e a página de cada registro mostra os registros vinculados a ele.
4. Arrastar um negócio para outra coluna no pipeline muda sua etapa e sua probabilidade de fechamento, e a lista de deals mostra ambos. Um cartão solto em qualquer lugar de uma coluna, inclusive mais para cima ou mais para baixo na própria coluna, fica lá após um refresh. Os totais e a receita esperada do quadro e das colunas mudam assim que o cartão se move. Um negócio adicionado em uma coluna começa nessa etapa, e negócios atrasados se destacam.
5. Uma atividade ou follow-up registrada em um contato ou negócio aparece na linha do tempo dele, do mais recente para o mais antigo, assim como uma entrada para cada mudança de etapa. Follow-ups aparecem no dashboard como próximos ou atrasados até serem marcados como concluídos.
6. Os números do dashboard batem com os dados e refletem um negócio marcado como ganho ou um novo follow-up.
7. Cada tela é nítida, moderna e profissional e segue a marca. O dashboard é visualmente impressionante, com um gráfico de linhas, um gráfico de barras e um visual do pipeline.
8. Antes de ser considerado concluído, alguém o usou de ponta a ponta em um navegador real, como um vendedor faria: cada seção e cada ação acima, cada tela conferida visualmente, sem erros no console do navegador. Passar nos testes é necessário, mas não é suficiente.

## Questões em aberto

- Login, várias pessoas compartilhando os mesmos dados e um registro de quem fez o quê ficam para uma intenção futura.
- Disponibilizar o Accountable para pessoas além do computador em que ele roda também fica para depois.