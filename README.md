# ⏱️ Pomodoro com Tarefas e Hábitos

Uma aplicação web completa para gestão de tempo e produtividade que combina a **Técnica Pomodoro**, uma **lista de tarefas** integrada e um **quadro semanal de hábitos**, tudo em um único arquivo HTML leve e responsivo.

## ✨ Funcionalidades

### 🍅 Cronômetro Pomodoro
* **Ciclos Configuráveis:** Alterne entre **Foco**, **Pausa curta** e **Pausa longa** com indicador circular de progresso em tempo real.
* **Acompanhamento Visual:** Pontos indicadores mostram quantos ciclos de foco já foram concluídos antes da pausa longa, além de um contador diário de focos finalizados.
* **Título Dinâmico na Aba:** Exibe o tempo restante e o modo atual diretamente no título da aba do navegador.
* **Alertas Sonoros:** Emite dois tons suaves sintetizados via *Web Audio API* (sem depender de arquivos `.mp3` externos) ao final de cada ciclo.
* **Retomada Inteligente:** Mesmo que você feche ou recarregue a página com o cronômetro rodando, o tempo decorrido continua sendo calculado com precisão.

### ✅ Lista de Tarefas Integrada
* **Foco Direcionado:** Selecione uma tarefa como **Ativa** para exibi-la dentro do cronômetro durante o ciclo de foco.
* **Contagem de Pomodoros por Tarefa:** Cada ciclo de foco concluído incrementa automaticamente o contador da tarefa ativa.
* **Gerenciamento Simples:** Adicione novas tarefas, marque como concluídas, exclua itens individuais ou limpe todas as concluídas de uma só vez.

### 📅 Quadro Semanal de Hábitos
* **Grade de Segunda a Domingo:** Acompanhe hábitos diários e metas de leitura ao longo da semana.
* **Cálculo de Taxa de Acerto:** Exibe a porcentagem de conclusão individual por hábito e o desempenho geral da semana até o dia atual (dias futuros ficam bloqueados para evitar marcações antecipadas).
* **Virada Automática de Semana:** Toda segunda-feira, a aplicação salva a taxa final da semana anterior no histórico (exibindo as últimas 4 semanas) e reinicia a grade automaticamente.

### 🎨 Interface e Persistência
* **Tema Claro e Escuro:** Adapta-se automaticamente às configurações do sistema operacional (`prefers-color-scheme`), com suporte a redução de movimento (`prefers-reduced-motion`).
* **Salvamento Local:** Todas as tarefas, hábitos, histórico e configurações são armazenados localmente no `localStorage` do navegador.

## ⚙️ Configurações Personalizáveis

No menu **Configurações** abaixo do cronômetro, você pode ajustar:
* **Duração do Foco:** 1 a 180 minutos (padrão: `25 min`).
* **Pausa Curta:** 1 a 60 minutos (padrão: `5 min`).
* **Pausa Longa:** 1 a 120 minutos (padrão: `15 min`).
* **Ciclos até a pausa longa:** 2 a 12 ciclos (padrão: `4 ciclos`).
* **Início automático:** Inicia o próximo ciclo automaticamente ao término do atual.
* **Som de aviso:** Ativa ou desativa o alerta sonoro (com botão de teste integrado).

## ⌨️ Atalhos de Teclado

| Atalho | Ação |
| :--- | :--- |
| `Espaço` | Inicia ou pausa o cronômetro (quando fora de campos de texto) |

## 🚀 Como Usar

1. Abra o arquivo `index_2.html` (ou `index.html`) em qualquer navegador moderno.
2. Adicione suas tarefas do dia e clique em **Focar** naquela que deseja priorizar.
3. Clique em **Iniciar** (ou pressione `Espaço`) para começar seu primeiro ciclo de foco.
4. Use o quadro inferior para marcar seus hábitos diários ao longo da semana.
