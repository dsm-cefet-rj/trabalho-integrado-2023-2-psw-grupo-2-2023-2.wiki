# Plano de comunicações

Tipo de comunicação | Propósito | Público-alvo | Método/Local | Frequência | Formato | Remetente
-- | -- | -- | -- | -- | -- | --
Reunião semanal | Verificar o andamento do projeto, atualizar progresso e definir escopo da próxima semana. | Equipes de Gerência e PSW | Microsoft Teams | Semanal | Chamada | Equipe de Gerência
Comunicação de rotina | Elucidar dúvidas, solicitar e enviar pendências ou feedback | Equipes de Gerência e PSW | Microsoft Teams ou WhatsApp | Conforme demanda | Mensagens de texto | Equipes de Gerência e PSW
Apresentação Gerência | Permitir ao professor responsável acompanhar o andamento da equipe de gerência. | Professor | Sala de aula | Semanal | Presencial | Equipe de Gerência
Apresentação PSW | Permitir ao professor responsável acompanhar o andamento da equipe de desenvolvimento. | Professor | Sala de aula | Semanal | Presencial | Equipe de PSW
Entregas de arquivos e documentos | Permitir ao professor responsável o acompanhamento dos entregáveis referentes à gestão do projeto. | Professor | GitHub Wiki | Semanal | Postagem na wiki do GitHub | Equipe de Gerência
Entregas de código e funcionalidades | Permitir ao professor responsável o acompanhamento dos entregáveis referentes ao desenvolvimento do software. | Professor | GitHub | Diária | Commits no repositório do GitHub | Equipe de PSW


# Definição de probabilidade e impacto

Escala          | Probabilidade  | Tempo       | Custo        | Qualidade
--------------  | -------------- | ----------- | ------------ | ----------
5 (Muito alto)  | >70%           | >6 semanas  | R$ 2101-4200 | Impacto muito significativo sobre a funcionalidade geral
4 (Alto)        | 51-70%         | 4-6 semanas | R$ 2101-3000 | Impacto significativo sobre a funcionalidade geral
3 (Médio)       | 31-50%         | 3-4 semanas | R$ 1501-2100 | Algum impacto em áreas funcionais essenciais
2 (Baixo)       | 11-30%         | 2-3 semanas | R$ 601-1500  | Impacto secundário sobre a funcionalidade geral
1 (Muito baixo) | 1-10%          | 1 semana    | <R$ 600      | Impacto secundário sobre funções secundárias
0 (Nulo)        | <1%            | Nenhum      | Nenhum       | Nenhuma mudança em nenhuma funcionalidade


# Análise qualitativa dos riscos

Número do risco | Descrição do risco | Probabilidade<br>(1 a 5) | Impacto<br>(1 a 5) | Estratégia de mitigação | Plano de ação
-- | -- | -- | -- | -- | --
1 | Risco de cancelamento do projeto por desistência da   equipe (falta de recursos humanos) | 1 | 5 | Aceitar | Não há o que fazer para mitigar, com o projeto completamente cancelado teríamos apenas que aceitar.
2 | Falta de habilidades técnicas | 3 | 4 | Prevenir | <li>assistir os vídeos do professor</li><li>Procurar cursos ou vídeos que ensinem a utilizar as ferramentas</li></ul>
3 | Risco financeiro (orçamento insuficiente) | 2 | 5 | Prevenir | <li>Revisão dos planejamentos anteriores</li><li>Diminuição de custos</li></ul>
4 | Falta de documentação | 4 | 0 | Prevenir | <li>Documentar através do docs as atividades feitas</li></ul>
5 | Inviabilidade de execução do projeto devido à ausência de APIs para consumir dados dos times, jogadores e campeonatos | 5 | 5 | Prevenir | <li>Levantamento das soluções existentes</li><li>Definição do escopo com base nas opções disponíveis</li><li>Uso de dados simulados até que seja possível a integração, possibilitando a continuidade do desenvolvimento</li></ul>
6 | Falha na comunicação entre as equipes | 2 | 2 | Prevenir | <ul><li>Marcar reuniões</li><li>Manter comunicação via mensagem para saber do andamento do projeto</li><li>Reavaliar o plano de comunicação</li></ul>
7 | Entregáveis incompletos e/ou ausentes | 3 | 5 | Prevenir | <li>Promover reuniões para analisar o problema</li><li>Ver possíveis soluções</li></ul>
8 | Má gestão do tempo | 3 | 3 | Prevenir | <li>Reforçar a tentativa de trabalhar no mínimo 2 horas por dia no projeto</li></ul><li>Tentar entender o motivo da má gestão</li><li>Alterar o cronograma para compensar o atraso, se possível</li>
9 | Falta de infraestrutura dos desenvolvedores (problemas com computadores e equipamentos) | 0 | 3 | Mitigar | Utilização dos laboratórios do CEFET para manutenção das atividades
10 | Funcionalidades ausentes, bugs ou incorreções que impeçam a utilização do software | 3 | 4 | Mitigar | <ul><li>Incorporar ferramentas de rastreamento de bugs, como o GitHub Issues</li><li>Realizar testes semanais a cada nova funcionalidade incluída</li><li>Realizar testes internos antes do lançamento de   novas versões</li><li>Inclusão de horas extras para correção de bugs</li></ul>

# Análise quantitativa dos riscos

> Para os cálculos do custo estimado, considera-se *R$ 30* o valor do homem-hora e 10 horas por semana de trabalho.

Número do risco | Descrição do risco | Probabilidade (%) | Atraso médio (semanas) | Atraso provável (horas) | Custo estimado
-- | -- | -- | -- | -- | --
1 | Risco de cancelamento do projeto por desistência da equipe (falta de recursos humanos) | 20% | 2,5 | 1,5 | R$ 300
2 | Falta de habilidades técnicas | 40% | 3,5 | 14 | R$ 1.134
3 | Risco financeiro (orçamento insuficiente) | 20% | 2,5 | 5 | R$ 400
4 | Falta de documentação | 40% | 3,5 | 14 | R$ 1.134
5 | Inviabilidade de execução do projeto devido à ausência de APIs para extrair dados de investimentos do mercado | 85% | 7 | 60 | R$ 4.788
6 | Falha na comunicação entre as equipes | 20% | 2,5 | 5 | R$ 400
7 | entregáveis incompletos | 40% | 3,5 | 14 | R$ 1.134
8 | má gestão do tempo | 40% | 3,5 | 14 | R$ 1.134
9 | Falta de infraestrutura dos desenvolvedores (problemas com computadores e equipamentos) | 5,5% | 1 | 0,5 | R$ 44
10 | Funcionalidades ausentes, bugs ou incorreções que impeçam a utilização do software | 40% | 3,5 | 14 | R$ 1.134

<table>
  <tr>
    <td>Custo estimado total</td>
    <td><b>R$ 11.346</b></td>
  </tr>
  <tr>
    <td>Margem para riscos não calculados</td>
    <td><b>5%</b></td>
  </tr>
</table>