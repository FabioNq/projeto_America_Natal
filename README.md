# Dashboard Histórico do Elenco — América Futebol Clube (2023–2026)

Documentação técnica e funcional do painel desenvolvido no **Power BI** para análise de desempenho individual, minutagem, efetividade ofensiva e disciplina dos atletas do **América Futebol Clube (Natal - RN)** entre as temporadas de **2023 e 2026**.




---

## Objetivo do Projeto

Centralizar e transformar os dados históricos do elenco em indicadores visuais intuitivos, permitindo à comissão técnica, analistas de desempenho e torcedores acompanhar:
* A regularidade e o tempo de utilização dos atletas em campo.
* O volume e a eficiência ofensiva (gols absolutos e média por partida).
* O histórico disciplinar (cartões amarelos e vermelhos).

---

### Fonte de Dados: 

Acesse o [site oficial ogol](https://www.ogol.com.br/equipe/america-rn/2616/jogadores?compet_id_jogos=0&pais=0&epoca_stats_id=155&pos=0&o=ca)



### Dicionário de dados: 

| Variável | Nome Completo | Tipo de Dado | Descrição |
| :--- | :--- | :--- | :--- |
| **jogador** | Nome do Jogador | Texto (`string`) | Nome completo ou apelido esportivo do atleta. |
| **Posicao** | Posição | Texto (`string`) | Posição de atuação em campo (ex.: Goleiro, Zagueiro, Meio-campo, Atacante). |
| **J** | Jogos | Numérico (`int`) | Total de partidas disputadas pelo jogador na temporada. |
| **GM** | Gols Marcados | Numérico (`int`) | Quantidade total de gols feitos pelo atleta. |
| **MG** | Média de Gols | Numérico (`float`) | Média de gols marcados por partida (`GM / J`). |
| **T** | Titular | Numérico (`int`) | Número de jogos em que o atleta iniciou a partida entre os titulares. |
| **RU** | Reserva Utilizado | Numérico (`int`) | Número de jogos em que entrou no decorrer da partida vindo do banco. |
| **M** | Minutos Jogados | Numérico (`int`) | Tempo total (em minutos) em que o jogador esteve em campo. |
| **A** | Cartões Amarelos | Numérico (`int`) | Quantidade de cartões amarelos recebidos. |
| **AA** | Duplo Amarelo | Numérico (`int`) | Expulsões ocorridas após receber o segundo cartão amarelo na mesma partida. |
| **V** | Cartões Vermelhos | Numérico (`int`) | Quantidade de cartões vermelhos diretos recebidos. |
| **Temporada** | Temporada | Texto (`string`) | Ano ou período competitivo referente às estatísticas (ex.: `2025`, `2025/26`). |




## Estrutura do Painel

### 1. Menu Lateral de Filtros (Segmentadores)
Localizado na barra lateral esquerda com a identidade visual do clube, permite segmentar dinamicamente todos os visuais da página:
* **Temporada (2023 - 2026):** Filtra os dados por ano específico (ex.: `2026`) ou permite a visualização consolidada de todo o período.
* **Posição:** Segmenta os atletas por setor/função em campo (ex.: `Todos`, Goleiro, Zagueiro, Lateral, Meio-campo, Atacante).

---

### 2. Cartões de Destaque (KPIs Principais)
Localizados no topo do dashboard, apresentam de forma imediata os líderes absolutos conforme os filtros selecionados:
* **Total de Jogos:** Destaca o atleta com maior número de partidas disputadas no recorte selecionado.
* **Total de Gols:** Exibe o principal goleador no critério geral de gols acumulados.
* **Líder em Minutagem:** Indica o jogador com maior tempo acumulado em campo (em minutos).
* **Artilheiro do Período:** Evidencia o maior artilheiro dentro da janela temporal filtrada.

---

### 3. Análises de Regularidade e Tempo de Jogo (Gráficos de Colunas)
* **Jogadores com Mais Jogos:** Ranking em colunas verticais com os **Top 10 atletas** que mais entraram em campo, exibindo os rótulos de dados exatos acima de cada barra.
* **Maior Minutagem em Campo:** Ranking em colunas verticais com os **Top 10 atletas** com maior volume de minutos jogados (formatados em milhares, ex.: `2,8 Mil`), permitindo cruzar quem entra em mais jogos versus quem permanece mais tempo em campo.

---

### 4. Análises Ofensivas e Disciplinares (Gráficos de Barras Horizontais)
* **Artilharia (gols):** Ranking horizontal dos **Top 5 goleadores** em números absolutos no recorte selecionado.
* **Média de gols por partida:** Ranking horizontal dos **Top 5 atletas mais eficientes**, calculado pela razão entre gols marcados e partidas disputadas (formatado com duas casas decimais, ex.: `0,50`). Permite identificar jogadores com alta taxa de conversão mesmo com menos jogos.
* **Total de Cartões:** Gráfico de barras empilhadas que apresenta os **Top 5 atletas mais advertidos**, diferenciando visualmente:
  * 🟨 **Cartões Amarelos** (`Soma de total_amarelos`)
  * 🟥 **Cartões Vermelhos** (`Soma de total_vermelhos`)

---

### 5. Funcionamento do Dashboard : 



https://github.com/user-attachments/assets/b44d33a4-5374-4c3b-a434-cf8e048adb90








