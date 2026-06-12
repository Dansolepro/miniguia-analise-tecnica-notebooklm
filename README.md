# Miniguia de Estudos: Análise Técnica de Mercado Financeiro e Psicologia para Trader

Este repositório foi desenvolvido como entrega do Desafio de Projeto no Bootcamp da DIO. O objetivo principal foi utilizar a IA NotebookLM como ferramenta de aprendizagem ativa para consolidar conceitos de trading.

## 🎯 Contexto e Objetivos
O assunto escolhido para este caderno temático foi a **Análise Técnica e a Psicologia no Trading**, pois o sucesso no mercado financeiro depende do equilíbrio entre a leitura gráfica e o controle emocional.
Meus objetivos de estudo foram:
* Identificar padrões gráficos essenciais para tomada de decisão.
* Compreender os gatilhos emocionais (ganância e medo) que afetam o trader.
* Criar um guia rápido de consulta para revisões antes ou durante as sessões de mercado.

## 📚 Curadoria de Fontes
Para alimentar o NotebookLM, selecionei as seguintes fontes:
1. [Al Brooks - Trading Price Action Trends] - Livro focado em padrões gráficos e Price Action.
2. [Mark_Douglas -_Trading_in_the_Zone] - Livro voltado para o controle de mentalidade e gerenciamento de risco.
3. [Análise Técnica Explicada - Marting Pring EP 01 - Tendências / Ciclos de Negocio / Teoria de Dow] - Vídeo focado em aplicação prática de análise técnica.
4. [Andrew Smith - Ferramentas Mentais Para Traders] - Livro sobre disciplina e rotina operacional do trader.

## 🧠 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)
Durante as interações com o NotebookLM, testei diferentes abordagens:

* **Prompt Inicial:** "Como identificar as correções de 3 a 5 barras na prática?"
  * *Resultado:* Resposta correta, completa e precisa. Retornou formas de identificação vizual e contagem, contexto de médias móveis, sinais de exaustão e gatilhos..
* **Prompt Refinado:** "Baseado em todos os arquivos que enviei, crie para mim uma única estratégia para realizar operações de Day trade e que tenha uma boa base estatística. Aliado a estratégia técnica, retorne para mim também um passo a passo comportamental de como reagir em dias de perda e em dias de exitação."
  * *Resultado:* A IA cruzou os dados e retornou a Estratégia de Convergência de Médias e Contexto (ECMC) — que integra o gerenciamento de risco rigoroso de Mark Douglas, a precisão técnica de Oliver Velez e Al Brooks, e o suporte comportamental da psicologia do trading, retornou ponto de entrada, de stop, realização parcial e final, além de uma série de instruções comportamentais para os dias de perda e de exitação..
* **Dificuldade Encontrada (Ciazatriz):** Por falta de mais conteúdos de livros em pdf e espaço por limite de tokens(máximo 50), algumas teorias de análise ficaram limitadas ao que estava presente em vídeos, como ondas de Elliot e Fibonacci que poderiam ser mais aprofundados e completos. Acredito que inserindo mais conteúdos de boa qualidade e completos, como novos arquivos de livros sobre gestão de risco, podeia extrair muitos mais a ponto de ser um guia definitivo para traders"*.

---

# 📘 Miniguia de Estudos: Análise Técnica e Psicologia para Trader

Este documento consolida a estratégia operacional, os fundamentos técnicos e o suporte comportamental extraídos de 50 fontes fundamentais sobre o mercado financeiro.

---

## 📈 1. Estratégia: Convergência de Médias e Contexto (ECMC)

A estratégia foca em operar a favor da tendência principal, utilizando médias móveis como áreas de valor e o *Price Action* para gatilhos de precisão.

### Configuração do Gráfico (Análise Top-Down)
*   **Gráfico Diário:** Define o viés do dia (Alta se acima da 20ma ascendente; Baixa se abaixo da 20ma descendente).
*   **Gráfico de 15 minutos:** O "núcleo" para identificar suportes, resistências e tendências claras sem o ruído de tempos menores.
*   **Gráfico de 5 ou 2 minutos:** Utilizado para a execução e refino dos gatilhos.
*   **Indicadores:** Média Móvel Simples de 20 (20ma), Média Móvel Simples de 200 (200ma) e Média Móvel Exponencial de 8 (8ma).

### Gatilhos Operacionais (VBS e VSS)
*   **Compra (Velez Buy Setup - VBS):** 
    1. Preço acima da 20ma, e 20ma acima da 200ma.
    2. Correção de **3 a 5 barras** em direção à 20ma.
    3. Entrada 0,01 acima da máxima de uma **Barra Estreita (NRB)** ou **Cauda de Fundo (Bottoming Tail)** na média.
*   **Venda (Velez Sell Setup - VSS):**
    1. Preço abaixo da 20ma, e 20ma abaixo da 200ma.
    2. Rali de **3 a 5 barras** em direção à 20ma.
    3. Entrada 0,01 abaixo da mínima de uma **NRB** ou **Cauda de Topo (Topping Tail)** na média.

---

## 🛡️ 2. Gerenciamento de Risco e Base Estatística

O sucesso a longo prazo depende da aceitação da natureza probabilística do mercado.

*   **Regra das Três Barras:** Estatisticamente, a chance de retração imediata é de 70% após o mercado correr 3 ou mais barras fortes da mesma cor sem pausa.
*   **Risco por Trade (MRT):** Arrisque no máximo **1% a 2%** do capital total por operação.
*   **Limite de Perda Diária (MRD):** Pare de operar após **3 stops seguidos** para evitar o "dia de fúria".
*   **Alvos e Parciais:** 
    *   Realize parcial de 50% em **1:1** ou **0,30%** de ganho no ativo.
    *   Conduza o restante pela **8ma** (Trailing Stop).

---

## 🧠 3. Passo a Passo Comportamental

### Como reagir à Hesitação (Medo de Clicar)
Diante de um sinal válido, faça estas 5 perguntas para racionalizar a entrada:
1. Esta operação faz parte do meu plano testado?
2. O que me faz pensar que ela é vencedora (contexto)?
3. Qual o pior que pode acontecer (Stop Loss)?
4. Eu posso sobreviver financeiramente a esse Stop?
5. O que devo fazer agora? (Resposta: Executar).

### Como reagir em Dias de Perda
1. **Aceitação:** O Stop é uma ferramenta de proteção, não um erro pessoal.
2. **Regra do Time-Out:** Após qualquer operação, saia da frente da tela por **15 minutos** para regular o sistema nervoso.
3. **Autorresponsabilidade:** Você é o único responsável pelos seus resultados; o mercado é neutro.

---

## 📝 4. Resumo Estruturado dos Pilares Técnicos

*   **Teoria de Dow:** Os preços descontam tudo e se movem em tendências confirmadas pelo volume.
*   **Ondas de Elliott e Fractais:** O mercado segue ciclos de impulsão e correção que se repetem em todos os tempos gráficos.
*   **Price Action:** A leitura de barras individuais (Candlesticks) revela a psicologia dos participantes.
*   **Médias Móveis:** A 20ma representa o valor justo; o preço tende a retornar a ela como um imã.

---

## 📖 5. Glossário de Conceitos Chave

*   **VBS / VSS:** Setups de compra/venda baseados em correções na média móvel.
*   **NRB (Narrow Range Bar):** Barra de amplitude pequena que precede grandes expansões.
*   **PDC (Prior Day's Close):** Fechamento do dia anterior; atua como suporte ou resistência poderosa.
*   **Dia de Fúria:** Estado emocional de perda de controle onde o trader tenta "se vingar" do mercado.
*   **Stop Técnico:** Saída posicionada onde a premissa técnica da operação é invalidada.

---

## ⌨️ 6. Prompts Reutilizáveis para Revisão

*   *"Com base nas táticas de Oliver Velez, descreva o checklist para um VBS de alta probabilidade."*
*   *"Aja como Marília Lima e me dê 3 dicas para reduzir a ansiedade antes da abertura do mercado."*
*   *"Explique a diferença entre Stop Técnico e Stop Financeiro conforme os arquivos de Análise Técnica."*
*   *"Como identificar o esgotamento de uma correção de 3 a 5 barras utilizando a média móvel de 20?"*
