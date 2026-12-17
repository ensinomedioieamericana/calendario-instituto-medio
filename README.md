# Calendário Instituto — edição pública
Calendário escolar de consulta, hospedado no GitHub Pages. Sem API, login, banco externo ou token no navegador. Ative Pages em Settings > Pages > Deploy from a branch > main > /(root). Atualizações: edite apenas data/events.json e mantenha seed.js sincronizado para a primeira abertura/offline. Datas excluídas em excludedDates (AAAA-MM-DD). Não inclua rascunhos, dados pessoais ou credenciais. O service worker mantém a última versão consultada para acesso offline; atualização pela rede quando disponível. Notificações internas (sem push): novos eventos são detectados automaticamente por ID; mantenha os IDs estáveis e não altere NOTIFICATION_BASELINE em app.js. Os 28 eventos existentes na implantação não geram avisos. Leituras são armazenadas localmente por dispositivo.

Endereço oficial: https://ensinomedioieamericana.github.io/calendario-instituto-medio/

## Comunicados
Edite data/comunicados.json (inicialmente vazio). Cada item em announcements deve ter id único e estável, title, message (texto simples), start e end (AAAA-MM-DD, inclusivos), type (info, important, urgent), frequency (once, daily, always). Use um novo ID para um novo comunicado. A frequência once exige clicar em Entendi; daily volta no próximo dia de Brasília; always reaparece em cada abertura da página. Fechar sem confirmar adia até a próxima abertura. O sino mostra comunicados vigentes e novos eventos; marcar como lida não substitui Entendi. Não publique dados pessoais.

## PDF
Baixar PDF gera localmente uma lista cronológica por mês, semestre ou ano (opção trimestral temporariamente indisponível até definição das datas oficiais), filtrando categorias. Eventos de vários dias aparecem uma vez, com intervalo e exclusões.


## Provas oficiais
Categorias prova-1em, prova-2em e prova-3em incluem provas oficiais e simulados regulares. A categoria `simulado` (rótulo Aplicações extras) é reservada a simulados extras e provas substitutivas; o identificador existente preserva as preferências de filtro. Cadastre as substitutivas em um único evento por data/horário comum com `segments` contendo as séries (ex.: 1EM, 2EM, 3EM), `description` com as disciplinas separadas por série e `subjects` com a união das disciplinas para manter o filtro. examReminder:true habilita lembrete pessoal de provas oficiais: 11 dias antes, prazo 10 dias antes, dias corridos. O lembrete termina após a prova ou ao marcar envio/cancelar. Exportação .ics com alerta às 8h de Brasília. notificationBatch suprime notificações individuais de uma publicação em lote; comunicado popup:false aparece somente no sino. Eventos avulsos sem notificationBatch mantêm notificações automáticas.


## Filtros por disciplina
Use subjects (lista de nomes exatos das disciplinas) em provas e substitutivas; os simulados não têm disciplina individual. O seletor recolhível cruza disciplina com as categorias escolhidas e limita a agenda e o PDF. A busca textual continua global. As preferências são locais por dispositivo. A opção Todas as categorias no PDF ignora somente a seleção de categorias, mantendo o filtro de disciplina.

## Ordem das notificações
Ao publicar um novo evento avulso ou comunicado, inclua `publishedAt` com data e hora de publicação em ISO 8601 UTC (ex.: `2026-12-15T19:42:11Z`). Ao atualizar o conteúdo ou datas de um aviso, atualize também esse campo; mantenha o ID para preservar o estado de leitura. O sino ordena eventos e comunicados pela publicação mais recente, não pela data do compromisso. Itens sem esse campo ficam no fim (comunicados antigos usam a data inicial como alternativa). Lembretes de envio pendentes continuam em destaque no topo, por prazo.
