# Checklist Orbis 1.4 — Android nativo

Checklist Orbis é um aplicativo independente de código aberto, licenciado sob MIT, com possibilidade de uso e comercialização. A agenda mensal é implementada diretamente com componentes Android e Java da plataforma: **não depende de Google Agenda, APIs do Google Agenda, serviços online ou biblioteca de calendário proprietária**. As ferramentas de compilação Android são usadas apenas para gerar o APK.

## Prioridades e cores

Cada tarefa possui uma prioridade entre cinco cores, selecionável ao criar ou editar:
1. Verde — prioridade 1
2. Azul — prioridade 2 (padrão)
3. Amarelo — prioridade 3
4. Laranja — prioridade 4
5. Vermelho — prioridade 5

Os cartões mostram um identificador com a cor e o nome da prioridade. A barra de filtros oferece **Todas, Verde, Azul, Amarelo, Laranja e Vermelho**. A seleção mostra somente as tarefas da prioridade escolhida no dia e recalcula o progresso geral com base nas tarefas filtradas. Os pontos coloridos no calendário representam a prioridade mais alta prevista para cada data dentro do filtro atual. As opções de filtro não alteram nem removem tarefas.

As tarefas criadas antes desta versão são mantidas e recebem prioridade 2 (azul) por padrão. A prioridade selecionada é armazenada no registro da tarefa.

## Agenda e progresso

- Calendário nativo mensal com dias selecionáveis, navegação por mês e botão Hoje.
- Uma única ocorrência ou repetição diária, semanal por dias escolhidos, mensal ou anual.
- Início agendável; término opcional por data ou por quantidade de ocorrências.
- Progresso individual de 0% a 100% em cada ocorrência e por data; em 100% a tarefa fica riscada.
- Exclusão de uma única ocorrência ou da série inteira.
- Dados armazenados localmente no celular, sem conta, servidores, internet nem sincronização com Google Agenda.
- Interface com 15 idiomas, inclusive as etiquetas de cor e os filtros.

## Compilação

No GitHub, abra a branch `checklist-orbis` e o workflow `Gerar APK Checklist Orbis (Android)`. Baixe o artefato `Checklist-Orbis-Android-APK` e extraia `app-debug.apk`.

Compilação local: Java 17, Android SDK 35 e Gradle 8.9:

```sh
gradle -p ChecklistOrbisAndroid :app:assembleDebug
```

## Atualizações e segurança

O identificador Android `com.orbis.meudia` e as preferências locais `meu-dia-dados-v1` foram mantidos para migração de dados. Entretanto, diferentes builds debug do GitHub Actions podem ter chaves de assinatura distintas, e a instalação de um APK sobre outro pode falhar. Não desinstale a versão antiga sem proteger suas tarefas; o projeto ainda precisa de uma assinatura fixa para atualizações sem perda de dados.

Licença: MIT, consulte `LICENSE` na raiz da branch.

## Backup local (novo)

Os botões **Exportar backup** e **Restaurar backup** ficam acima do calendário. O sistema Android permite escolher o destino e abrir um JSON, sem permissão ampla de arquivos ou acesso ao Google Agenda. O backup inclui todas as tarefas, cores, recorrências e históricos por data; a restauração exige confirmação antes de substituir as tarefas existentes. Arquivos incompatíveis ou maiores que 5 MiB são rejeitados. Guarde o arquivo em local seguro: o JSON não é criptografado. O idioma da interface e outras preferências não fazem parte do backup.

**Validação pendente em aparelho:** exportar, importar, cancelar e simular arquivos inválidos. A compilação CI verifica sintaxe e empacotamento, não substitui testes instrumentados.


## Ordem de execução do autor — 02/12/2026

Especificação obrigatória de evolução, não declaração de funcionalidades já implementadas. Trabalhar exclusivamente na branch checklist-orbis; nunca main. Preservar dados, backups, histórico, 15 idiomas, agenda própria offline e progresso 0–100%. Consultar pesquisas/progresso-15-concorrentes.md e pesquisas/concorrentes-checklist-orbis-2026-11-15.md e conferir HEAD/CI antes de alterar código.

### Cinco funções por tarefa, em ordem de implementação

1. **Eisenhower:** urgente/importante (fazer), importante/não urgente (planejar), urgente/não importante (delegar), nem urgente nem importante (reavaliar). Classificação independente das cores; filtros e integração com tarefas; nunca excluir automaticamente.
2. **Pomodoro:** ciclos de foco e pausas configuráveis, vínculo à tarefa e ocorrência, pausa/retomada, histórico por data, persistência e notificações offline. Testar recuperação após encerramento do processo.
3. **Modo Execução:** botão Executar dentro de cada tarefa. Configurar listas de aplicativos bloqueados por prioridade verde, azul, amarelo, laranja e vermelho, selecionadas pelo usuário; bloqueio cumulativo opcional. Ativar somente mediante consentimento local. Manter bloqueio até Concluído, independentemente do término do Pomodoro; desbloqueio emergencial explícito sem registrar conclusão falsa. Respeitar permissões Android, políticas de distribuição, revogação e desinstalação; nunca bloquear serviços essenciais. Não copiar código, marca ou interface do StayFree. Registrar estado e recuperação de modo seguro; não prometer bloqueio inviolável.
4. **Tarefa Compartilhada:** enviar tarefa a outro usuário ou vários usuários cadastrados por nome/e-mail; aceitar/recusar convite; acompanhar progresso individual e coletivo, conclusão e histórico por data. Suportar delegação, colaboração e execução individual compartilhada, permissões de edição/visualização/conclusão, comentários, anexos e notificações. Pomodoro e bloqueio permanecem locais e individuais, sem imposição remota. Projetar sincronização offline com fila, idempotência, resolução de conflitos e autorização por participante; tarefas pessoais permanecem offline. Supabase é opção técnica sujeita à autorização específica antes de integrar serviço externo.

5. **Multiplicador de Execuções:**

Exibir na lateral direita da tarefa recorrente com atrasos um multiplicador sugerido, riscado e inativo. A sugestão é 1 + quantidade de ocorrências anteriores vencidas e ainda não compensadas: zero atrasos, nenhum indicador; um atraso, 2× riscado; dois atrasos, 3× riscado; três atrasos, 4× riscado, e assim por diante. Não ativar automaticamente. Enquanto riscado, exigir somente a execução normal. Ao tocar e confirmar, retirar o risco e ativar a quantidade de execuções escolhida; permitir quantidade personalizada. O título e a descrição permanecem intactos: “Ler 5 páginas” com 3× significa três execuções separadas da mesma tarefa, não alterar a descrição para 15 páginas.

Registrar cada execução separadamente, com progresso e histórico; exibir concluídas/total e riscar a tarefa somente após todas as execuções exigidas. Vincular Pomodoro, timer e cronômetro a cada execução. No Modo Execução, manter bloqueio consentido até todas as execuções exigidas, respeitando saída emergencial. Preservar critérios de conclusão compartilhada. Não duplicar conclusões nem apagar datas originais de atraso. Definir antes da implementação como associar compensações às ocorrências vencidas, contabilizar limites de recorrência, tratar cancelamento, alteração do multiplicador ativo e participantes/intervalos; não presumir decisões ainda não aprovadas.

Persistir sugestão derivada e ativação explícita de forma consistente offline, com migração e backup retrocompatíveis. Testar zero, um e vários atrasos, ausência de ativação automática, confirmação, progresso parcial, reinício, restauração, acessibilidade (anunciar sugerido/inativo versus ativo), idiomas e ausência de dupla contagem. Não interpretar o conteúdo textual da tarefa para multiplicar quantidades.

### Configurações universais de todas as tarefas

- Prioridades: verde (1), azul (2), amarelo (3), laranja (4), vermelho (5). Preservar valores existentes.
- Recorrência: anual, mensal, semanal, diária, única e personalizada (intervalo e unidade, dias selecionados quando aplicável).
- Limite: execução única, até N conclusões efetivas, até data definida ou sempre. Frequência única implica execução única. Não confundir quantidade de conclusões com quantidade de ocorrências agendadas; preservar semântica de séries antigas na migração. Ocorrências perdidas não contam como concluídas.
- Critério: somente uma pessoa precisa concluir ou todas as pessoas precisam concluir. Aplicar por ocorrência; em tarefa individual vale o próprio usuário. Contabilizar cada conclusão coletiva uma única vez, mesmo com sincronização repetida.
- Horários: dia todo, um intervalo início/término ou múltiplos intervalos adicionáveis/removíveis no mesmo dia, sem limite fixo de dois ou três. Exemplo: levar cachorros para passear diariamente às 07:00–07:30, 12:00–12:30 e 17:30–18:00. Uma tarefa principal, vários blocos na agenda; validar horários, sobreposições e duração. Preservar histórico por ocorrência e intervalo, notificações de início/término e tempo planejado/real. Proposta a validar: conclusão separada por intervalo, todos os intervalos necessários para concluir o dia, distribuição de intervalos entre participantes; Modo Execução por intervalo sem desbloqueio automático por horário. Definir explicitamente interação entre critério de participantes e intervalos antes de implementar.

### Critérios de execução e aceite

Implementar em incrementos reais, com migrações retrocompatíveis, testes unitários e instrumentados, compilação APK e regressões via GitHub Actions por evento push. Verificar recuperação persistente, importação de backups v1/v2 e interrupção real entre lojas; não repetir correções já comprovadas. Testar limites de recorrência, datas de fim de mês/ano, múltiplos horários, conclusão concorrente, permissões revogadas, reinício e funcionamento offline. Preservar assinatura e não expor chaves. Distinguir build, emulador e aparelho físico. Registrar links reais de commits, jobs e artefatos. Após as cinco prioridades e configurações universais, retomar os 15 concorrentes na ordem revisada (Microsoft To Do em foco, TickTick 14º, Todoist 15º). Nenhuma integração com Google Agenda. Não publicar em lojas sem autorização.

### Gerência por entregas

Gerência por entregas — substitui a execução horária: (1) ChatGPT analisa o estado e emite link e ordem para Gemini; (2) autor encaminha e devolve arquivos e resultados; (3) ChatGPT audita, integra e testa quando possível, solicita correções ou emite a próxima ordem. Repetir somente após a entrega, sem agendamento horário. Não declarar implementação ou testes sem evidência.

## Orbis AI — versão paga e MVP (03/12/2026)

Objetivo e comercialização. Orbis AI (nome provisório) será o assistente conversacional interno exclusivo da versão paga. O plano gratuito mantém a criação manual, agenda própria e as cinco funções principais: Eisenhower, Pomodoro, Modo Execução, Tarefas Compartilhadas e Multiplicador de Execuções, conforme forem implementadas. Preservar a diretriz anterior de cobrança por armazenamento/uso pré-pago; preço, franquias de IA e modalidade de pagamento ainda serão definidos. O núcleo pessoal permanece offline e independente da IA.

MVP — fluxo obrigatório. O usuário abre o chat interno, conversa em linguagem natural sobre seu objetivo, rotina e restrições. A IA faz perguntas quando faltarem dados relevantes e sugere um cartão editável com título, frequência e descrição. O usuário pode revisar, editar, rejeitar ou confirmar. Somente após confirmação explícita o aplicativo cria a tarefa pelo fluxo normal, com identificador próprio, persistência e validações existentes. Nenhuma mensagem isolada cria, altera ou exclui tarefas automaticamente. Exemplo: “Quero estudar inglês 30 minutos por dia” → título: Estudar inglês; frequência: diária; descrição: 10 minutos de vocabulário, 10 de gramática e 10 de conversação.

Frequências e campos. Suportar as frequências anual, mensal, semanal, diária, única e personalizada, solicitando detalhes indispensáveis para recorrências específicas. Não inventar horários ou compromissos. O MVP exige somente os três campos centrais; sugestões adicionais de prioridade, horários, limite de conclusões, quadrante de Eisenhower, Pomodoro, Modo Execução, divisão entre participantes e multiplicador ficam como extensões planejadas, sempre editáveis e dependentes de confirmação. A IA não ativa bloqueios, envia convites ou confirma multiplicadores por conta própria.

Arquitetura proposta. Qwen é o candidato preferencial, ainda sem modelo ou fornecedor definitivo. Verificar licença comercial do modelo exato, qualidade em português e nos idiomas do aplicativo, capacidade de saída estruturada, latência, custo por tokens e infraestrutura. Usar uma camada de integração substituível, com backend de inferência autenticado, validação de esquema e enumerações de frequência, tratamento de respostas inválidas, limites de uso e prevenção de duplicação. Nunca colocar chaves de API no cliente ou no GitHub. Supabase é candidato para contas, direitos de acesso e histórico, sujeito à autorização de integração; não contratar serviços nem ativar cobranças nesta etapa.

Privacidade e confiabilidade. Enviar somente dados necessários ao diálogo, com transparência sobre processamento externo; não enviar toda a agenda ou anexos por padrão. Permitir apagar histórico de chat e definir retenção. Isolar contas e verificar direito ao plano pago no servidor. Em falta de internet, erro de inferência ou franquia esgotada, preservar a criação manual e informar a indisponibilidade sem perder rascunhos. Não prometer IA offline no MVP; avaliar inferência local posteriormente. A saída do modelo é uma sugestão não confiável até validação e confirmação.

Roteiro posterior ao MVP. Nível 1: criação conversacional de tarefas (MVP). Nível 2: organização com prioridades, frequências e horários. Nível 3: planejamento de objetivos em várias tarefas. Nível 4: análise de atrasos e produtividade. Nível 5: adaptação às preferências e ao histórico, mediante consentimento. Reorganização da agenda e memória personalizada são extensões futuras, não requisitos para liberar o primeiro MVP.

Critérios de aceite. Testar conversas em português e idiomas suportados, frequência inválida ou ambígua, edição e rejeição de sugestões, confirmação única e idempotente, persistência após reinício, isolamento de contas, acesso gratuito versus pago, falhas de rede, respostas inválidas, limites de consumo e ausência de alterações sem consentimento. Medir custo, latência e qualidade antes de definir preço. Registrar testes reais, commits e CI na branch checklist-orbis; nunca main. Preservar o ciclo de gerência por entregas e a auditoria atual de Eisenhower; não iniciar implementação da IA antes da autorização da etapa correspondente. Esta seção é especificação de MVP, não declaração de implementação.
