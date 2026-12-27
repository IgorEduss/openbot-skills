# Habilidades para OpenBot

36 habilidades em português para seis perfis. Cada pasta contém um arquivo `SKILL.md` que pode ser instalado separadamente.

## Importar por perfil

1. Abra **Loja → Habilidades** na página principal do OpenBot. Se estiver em **Suas habilidades**, volte um nível.
2. Copie o endereço da linha desejada abaixo e cole no campo **Busque ou cole um link do GitHub**. Se a opção não aparecer, confira se o servidor oferece importação do GitHub e se sua conta pode administrar habilidades.
3. Confira origem, revisão e instruções antes de adicionar. Selecione apenas o agente desejado e deixe desativada a distribuição automática a novos agentes. Se já houver uma habilidade com o mesmo nome, compare as versões antes de substituir.
4. Confira as habilidades habilitadas no perfil. Use um cenário fictício em uma conversa nova quando houver autorização para testar.

| Perfil | Habilidades | Endereço para colar no OpenBot |
| --- | ---: | --- |
| [Coordenador](skills/coordenador/) | 7 | `https://github.com/IgorEduss/openbot-skills/tree/main/skills/coordenador` |
| [Treinador](skills/treinador/) | 8 | `https://github.com/IgorEduss/openbot-skills/tree/main/skills/treinador` |
| [Nutri](skills/nutri/) | 8 | `https://github.com/IgorEduss/openbot-skills/tree/main/skills/nutri` |
| [Saúde](skills/saude/) | 6 | `https://github.com/IgorEduss/openbot-skills/tree/main/skills/saude` |
| [Professor](skills/professor/) | 2 | `https://github.com/IgorEduss/openbot-skills/tree/main/skills/professor` |
| [Financeiro](skills/financeiro/) | 5 | `https://github.com/IgorEduss/openbot-skills/tree/main/skills/financeiro` |

Para fixar uma revisão, substitua `main` pelo identificador completo do commit. Use a URL do repositório inteiro apenas se quiser consultar o catálogo completo.

## Uso e atualização

Em consultas, preserve os registros. Em uma simulação individual, descreva as decisões sem acionar outros agentes. Um teste de integração pode incluir mensagens reais com conteúdo fictício quando o usuário autorizar expressamente os participantes e a finalidade. Encerre a troca ao concluir o teste. A operação regular segue as permissões e as instruções privadas de cada perfil.

Publicar uma revisão não atualiza as cópias instaladas. Antes de importar, compare o conteúdo, preserve personalizações e mantenha a revisão anterior disponível para recuperação. Confira o resultado no perfil de destino.

## Configuração local

Defina nas instruções privadas do agente as fontes autorizadas, os limites de leitura e escrita, os responsáveis, os critérios de aprovação e os horários aplicáveis. As habilidades não configuram conectores, permissões ou automações. Na ausência de um dado obrigatório, peça a informação mínima e não invente registros.

O perfil Professor precisa do mapeamento das abas e dos campos da planilha utilizada. Treino, nutrição e saúde dependem de orientações individuais de profissionais habilitados. O perfil financeiro não realiza transações.

## Coordenador

- [`gestao-do-projeto`](skills/coordenador/gestao-do-projeto/SKILL.md) — Resuma as metas quando o usuário pedir uma visão geral ou quiser saber o que falta.
- [`planejamento-diario`](skills/coordenador/planejamento-diario/SKILL.md) — Prepare a véspera ou reorganize o restante do dia a pedido do usuário.
- [`planejamento-semanal`](skills/coordenador/planejamento-semanal/SKILL.md) — Monte uma semana de segunda a domingo e faça a revisão semanal.
- [`coordenacao-de-agentes`](skills/coordenador/coordenacao-de-agentes/SKILL.md) — Coordene um pedido que dependa de mais de uma especialidade.
- [`gestao-de-conflitos`](skills/coordenador/gestao-de-conflitos/SKILL.md) — Resolva incompatibilidades entre sono, família, trabalho, estudos, saúde e orçamento.
- [`revisao-de-metas`](skills/coordenador/revisao-de-metas/SKILL.md) — Consolide o fechamento mensal, o balanço trimestral e a comparação final do projeto.
- [`supervisao-da-equipe`](skills/coordenador/supervisao-da-equipe/SKILL.md) — Confira entregas, prazos e evidências dos especialistas, identifique conflitos entre áreas e acompanhe correções até a confirmação.

## Treinador

- [`avaliacao-fisica`](skills/treinador/avaliacao-fisica/SKILL.md) — Verifique as condições de entrada em um bloco e a tolerância ao horário de treino.
- [`periodizacao`](skills/treinador/periodizacao/SKILL.md) — Planeje a transição de adaptação para o próximo bloco e revisões de volume.
- [`elaborar-treino`](skills/treinador/elaborar-treino/SKILL.md) — Prepare musculação ou uma alternativa curta para o dia previsto.
- [`conduzir-treino`](skills/treinador/conduzir-treino/SKILL.md) — Conduza exercício por exercício, registre séries e retome uma sessão interrompida.
- [`biomecanica`](skills/treinador/biomecanica/SKILL.md) — Oriente um movimento, identifique regulagens ou compare estações de treino.
- [`progressao-de-cargas`](skills/treinador/progressao-de-cargas/SKILL.md) — Calcule a próxima meta com base na execução e na margem de repetições.
- [`treinamento-aerobico`](skills/treinador/treinamento-aerobico/SKILL.md) — Oriente uma sessão de caminhada e decida se cabe avançar de etapa.
- [`revisao-de-desempenho`](skills/treinador/revisao-de-desempenho/SKILL.md) — Revise a semana e o bloco com o agente Saúde.

## Nutri

- [`avaliacao-alimentar`](skills/nutri/avaliacao-alimentar/SKILL.md) — Complete a avaliação alimentar antes de individualizar o plano.
- [`necessidades-nutricionais`](skills/nutri/necessidades-nutricionais/SKILL.md) — Estime necessidades e avalie se os dados permitem personalizar as refeições.
- [`planejamento-alimentar`](skills/nutri/planejamento-alimentar/SKILL.md) — Organize cardápio, hidratação e preparação em dias com e sem treino.
- [`receitas`](skills/nutri/receitas/SKILL.md) — Transforme ingredientes disponíveis em receitas reprodutíveis.
- [`substituicoes`](skills/nutri/substituicoes/SKILL.md) — Adapte uma refeição quando faltar um ingrediente ou mudar a preferência.
- [`compras`](skills/nutri/compras/SKILL.md) — Prepare a lista de compras da semana e estime o custo do cardápio.
- [`preparo`](skills/nutri/preparo/SKILL.md) — Organize o preparo em lote e a distribuição de marmitas.
- [`revisao-nutricional`](skills/nutri/revisao-nutricional/SKILL.md) — Avalie adesão e proponha mudanças a partir da semana observada.

## Saúde

- [`historico-clinico`](skills/saude/historico-clinico/SKILL.md) — Organize um relato, consulta ou restrição comunicada pelo usuário.
- [`composicao-corporal`](skills/saude/composicao-corporal/SKILL.md) — Receba medidas de composição corporal e circunferência.
- [`sono-e-recuperacao`](skills/saude/sono-e-recuperacao/SKILL.md) — Concilie dados da pulseira, dor muscular, disposição e impacto na rotina.
- [`acompanhamento-de-exames`](skills/saude/acompanhamento-de-exames/SKILL.md) — Resuma exames e prepare questões para a consulta.
- [`prevencao`](skills/saude/prevencao/SKILL.md) — Revise consultas, vacinação e sinais de alerta.
- [`revisao-integrada`](skills/saude/revisao-integrada/SKILL.md) — Conduza a revisão semanal com Treinador e Nutri.

## Professor

- [`central-de-estudos`](skills/professor/central-de-estudos/SKILL.md) — Consulte ou registre progresso de estudos no Google Sheets. Reconcilie sessões, tentativas, revisões e indicadores após interrupções.
- [`conduzir-sessao`](skills/professor/conduzir-sessao/SKILL.md) — Conduza uma sessão de estudo adaptativo com uma questão por vez, explicação guiada, revisão de retenção e retomada do progresso.

## Financeiro

- [`fechamento-mensal`](skills/financeiro/fechamento-mensal/SKILL.md) — Registre ou corrija o saldo investido informado para o fim de um mês.
- [`planejamento-financeiro`](skills/financeiro/planejamento-financeiro/SKILL.md) — Revise a meta e a formação da reserva.
- [`projecao-patrimonial`](skills/financeiro/projecao-patrimonial/SKILL.md) — Atualize cenários quando mudar renda, prazo, aportes ou despesas.
- [`orcamento`](skills/financeiro/orcamento/SKILL.md) — Avalie impacto de academia, refeições, equipamentos ou outras despesas.
- [`viabilidade-de-concursos`](skills/financeiro/viabilidade-de-concursos/SKILL.md) — Avalie com o Professor e o Coordenador uma inscrição ou viagem.
