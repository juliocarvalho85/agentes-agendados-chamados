# Agentes de IA Agendados: Acompanhamento de Chamados e Painéis de Risco

Dois agentes de IA encadeados que rodam sozinhos nos dias úteis: o primeiro atualiza uma planilha de controle de chamados, o segundo regenera painéis de acompanhamento a partir dela.

**Plataforma:** Claude (tarefas agendadas, projeto com instruções, conectores e controle do navegador)

**Contexto:** acompanhamento de chamados em projetos de implantação de software para vários clientes

**Papel:** projetei e implantei a solução (2026)

**Autor:** Julio Teles de Carvalho Neto · [LinkedIn](https://www.linkedin.com/in/juliocarvalho85)

> Texto adaptado para portfólio, com autorização da usuária. Nomes de pessoas, clientes, empresa e sistemas internos foram removidos ou generalizados.

---

## O problema

A líder de uma equipe de consultores mantém uma planilha de controle com os chamados abertos por cliente. Todos os dias alguém precisava:

1. abrir cada chamado no sistema de chamados e ler o histórico;
2. descobrir com quem o chamado está;
3. copiar as últimas movimentações para a planilha e marcar o que foi encerrado;
4. atualizar à mão os painéis de acompanhamento (chamados e risco de perda de clientes).

Trabalho repetitivo, demorado e sujeito a erro de digitação.

## A solução

| Agente | Quando roda | O que entrega |
|---|---|---|
| **Robô de chamados** | Dias úteis, 6h | Planilha de controle atualizada, resumo diário em HTML e arquivo de controle |
| **Atualizador de painéis** | Dias úteis, 7h | Dois painéis HTML atualizados: chamados e risco |

O segundo agente roda uma hora depois **de propósito**: ele depende da planilha que o primeiro acabou de atualizar. Quando a usuária chega, encontra a planilha em dia, o resumo do dia e os painéis prontos para a equipe e a gestão.

```
Sistema de chamados ──▶ Robô de chamados (6h) ──▶ Planilha de controle
                                │                         │
                                ▼                         ▼
                      Resumo diário (HTML)     Atualizador de painéis (7h)
                                                          │
                                                          ▼
                                           Painel de chamados · Painel de risco
```

## Como funciona

### Robô de chamados
1. **Preparar:** abre a planilha, lê o arquivo de controle do dia anterior e monta a fila de chamados abertos.
2. **Coletar:** para cada chamado, lê o histórico e separa os eventos por tipo (encaminhamento, texto, resposta, encerramento).
3. **Decidir:** compara o evento mais recente com o último registro da planilha. **Sem novidade, não mexe na linha.**
4. **Gravar** (só quando há novidade): fila atual, as 3 últimas movimentações em formato padronizado, data da última ação e data de encerramento. Destaca a linha atualizada e confere o texto gravado.
5. **Finalizar:** salva o estado da execução, gera o resumo diário e envia notificação no celular.

### Atualizador de painéis
1. Lê o procedimento no projeto.
2. Copia a planilha pela área de transferência (sem baixar arquivo); se ainda estiver em edição, espera e lê de novo.
3. Substitui os dados nos modelos dos painéis e valida o JavaScript e os totais.
4. Grava os painéis e envia um resumo do que mudou desde o dia anterior.

## Regras de segurança

- **Nunca faz login nem digita senhas.** Se a sessão expirar, para, não altera nada e avisa por notificação.
- Altera **somente as colunas autorizadas**; não toca na coluna de status nem em nenhuma outra.
- O atualizador de painéis **só lê** a planilha.
- Só usa dados da planilha e do sistema de chamados.
- Cada execução deixa um resumo e um arquivo de controle, o que permite **auditar** o que foi feito.

## Tratamento de erros

| Situação | Comportamento |
|---|---|
| Sessão expirada | Interrompe, não altera nada, avisa |
| Chamado não encontrado | Registra no resumo e segue para o próximo |
| Coluna mudou de posição | Confirma pelos cabeçalhos antes de gravar |
| Texto gravado incorretamente | Confere na barra de fórmulas e regrava |
| Planilha ainda em edição | Aguarda alguns minutos e lê de novo |

## Resultados

- **2 tarefas automatizadas** de ponta a ponta, rodando 5 dias por semana sem intervenção.
- **46 chamados** acompanhados por dia na carteira atual.
- **3 entregáveis por dia** gerados automaticamente: resumo diário e dois painéis.
- Piloto com 3 chamados antes de escalar para a carteira inteira.
- *Tempo economizado: ainda não medido. A estimativa inicial (5 minutos por chamado) será substituída por medição real.*

## Conceitos aplicados

- Engenharia de prompt para agentes autônomos (instruções autossuficientes, regras de segurança, formato de saída)
- Tarefas agendadas com fuso horário e execuções encadeadas
- Automação de navegador e coleta de dados via JavaScript
- Idempotência e controle de estado entre execuções
- Templates HTML com dados embutidos
- Observabilidade: resumo diário, notificação e contagens
- Escolha de modelo por tarefa: mais capaz para navegação complexa, mais rápido para regenerar painéis

## Aprendizados

- Começar por um piloto pequeno revelou problemas de interface antes de escalar.
- Editores de planilha web são frágeis para automação e exigem técnicas explícitas de digitação.
- As regras de negócio (o que conta como novidade, quantas movimentações mostrar) precisam ser decididas pela dona do processo e documentadas.
- Segurança por desenho: proibir login e limitar colunas reduz o risco de um agente autônomo causar dano.
- Encadear automações multiplica o valor: um dado atualizado alimenta vários entregáveis.

## Limites conhecidos

- Depende de o computador estar ligado, com navegador aberto e sessões válidas.
- Calendário de dias úteis, ainda sem tratamento de feriados.

## Próximos passos

- Medir o tempo real economizado e atualizar os resultados.
- Tratar feriados.
- Avaliar conexões diretas com a planilha e o sistema de chamados, para depender menos do navegador.
