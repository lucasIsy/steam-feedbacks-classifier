# Introdução

A arquitetura de dados criada transforma reviews de jogadores(texto) em dados estruturados, permitindo que os desenvolvedores de jogos possam monitorar a opinião da comunidade e desenvolver atualizações mais certeiras.

> Os conteúdos aqui não valem apenas para jogos ou reviews da Steam, mas toda área que dependa de analisar o feedbacks dos usuários para evoluir.

# O Grande Problema da Steam
Pelo fato dos jogadores escreverem suas reviews em um formato livre, o que é encontrado na prática é uma imensidão de conteúdos de baixo valor sendo parte deles extremamente nocivos. A tabela abaixo mostra alguns exemplos.

> Mesmo na era das IAs, a complexidade de automatizar esse processo garantindo segurança e eficiencia, faz as empresas e devs optarem pelos seus próprios meios para receber feedbacks.

| Anomalias | O que foi encontrado | Risco |
| :--- | :--- | :--- |
| **Conteúdo que viola termos de serviço (ToS)** | **termos que envolvem de menores de idade, racismo, ameaças, apologia a grupos terroristas +++** | **Bloqueio imediato nas APIs de IA e banimento em cloud (AWS, GCP)** |
| Spam complexo | o jogo é muito bom 123456 mas o que 312342850 deixa 2932a desejar é @#%$ 19231 | Demanda estratégia, mas não é 100% garantido que todos serão removidos |
| Spam simples | asdfjsadifjsidjfias | Pode sair com filtragem básica |
| Caracteres especiais | `[b][/b]`, `<div></div>`, `**markdown**` | Pode sair com filtragem básica |
| Imagens ASCII | ⠀⠀⢀⣀⠤⠿⢤⢖⡆⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>⡔⢩⠂⠀⠒⠗⠈⠀⠉⠢⠄⣀⠠⠤⠄⠒⢖⡒⢒⠂⠤⢄⠀⠀⠀⠀<br>⠇⠤⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠀⠀⠈⠀⠈⠈⡨⢀⠡⡪⠢⡀⠀<br>⠈⠒⠀⠤⠤⣄⡆⡂⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠢⠀⢕⠱⠀<br>⠀⠀⠀⠀⠀⠈⢳⣐⡐⠐⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠀⠁⠇<br>⠀⠀⠀⠀⠀⠀⠀⠑⢤⢁⠀⠆⠀⠀⠀⠀⠀⢀⢰⠀⠀⠀⡀⢄⡜⠀<br>⠀⠀⠀⠀⠀⠀⠀⠀⠘⡦⠄⡷⠢⠤⠤⠤⠤⢬⢈⡇⢠⣈⣰⠎⠀⠀<br>⠀⠀⠀⠀⠀⠀⠀⠀⠀⣃⢸⡇⠀⠀⠀⠀⠀⠈⢪⢀⣺⡅⢈⠆⠀⠀<br>⠀⠀⠀⠀⠀⠀⠀⠶⡿⠤⠚⠁⠀⠀⠀⢀⣠⡤⢺⣥⠟⢡⠃⠀⠀⠀<br>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠉⠀⠀⠀⠀⠀⠀⠀⠀ | Pode sair com filtragem básica |
| Emojis | Meu amigo na forma de mímico é um idiota 🤡📦💀😂 | Pode sair com filtragem básica |
| Ruído | `.`, `./@`, `........`, `123456789` | Pode sair com filtragem básica |

# As 3 partes da Arquitetura
Para facilitar o entendimento dos problemas resolvidos, trade-offs e objetivos, o projeto foi dividido em três partes: filtragem, fragmentação e classificação. 

<p align="center">
  <img alt="Fluxograma" src="assets/Fluxograma.jpeg" width="830">
</p>

### Filtragem:

Essa etapa garante três pontos:
1. Não sofrer banimento ou restrições das APIs
2. Garantir que apenas conteúdo útil avance para a etapa de fragmentação
    - Modelo de Decisão(Gemini, OpenAI, JEV, etc)
    - Testes de acertividade + evolução do prompt utilizando erros e contexto
3. Barrar a maior parte dos problemas de linguagem natural, economizando tokens e diminuindo o tempo de inferência.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/filtragem-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/filtragem-light.webp">
    <img alt="Fluxo de filtragem: Extração, Não inferência, Inferência (Gemini Decisions) e Fragmentação" src="assets/filtragem-light.webp" width="830">
  </picture>
</p>

## [Funil de Filtragem e Resultados](https://drive.google.com/drive/folders/1a2B3c4D5e6F7g8H9i0J_resultados-decisions)

| Estágio | *Mimesis* | *GTA V* |
| :--- | :--- | :--- |
| **Base** | `3.756` reviews | `893.039` reviews |
| **Filtragem base** | `-1.870` (`49,8%` retirados) | `-674.963` (`75,6%` retirados) |
| **Moderação local** | `-38` (`1,0%` retirados) | `-2.649` (`0,3%` retirados) |
| **Base final** | `1.848` reviews | `215.427` reviews |
| **Economia antes do decisions 1** | **`2.083.223` tokens** | **`738.305.893` tokens** |
| **Decisions 1** | `-320` (`17,3%`) · `1.192` aprovadas (`64,5%`) | — |
| **Decisions 2** | `107` recuperadas · `-229` descartadas | — |
| **Aprovadas (Fragmentação)** | **`1.299` reviews (`34,6%` da base)** | — |

---

### Desempenho dos Classificadores (*Mimesis*)

| Estágio | Observação | Desempenho |
| :--- | :--- | :--- |
| **Decisions 1 (`C1`)** | Sem contexto + testes e evolução dos prompts | `99,18%` de assertividade e `81,8%` de autonomia |
| **Decisions 2 (`Decisions v1`)** | Com contexto + testes e evolução dos prompts | `97,1%` restaurados |

[Por que utilizei o Decisions ao invés de uma LLM comum?](https://drive.google.com/drive/folders/1a2B3c4D5e6F7g8H9i0J_resultados-decisions)

## Fragmentação:
Para a classificação funcionar de forma eficiente, é necessário tornar cada fato relatado na review em fragmentos independente.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/fragmentacao-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/fragmentacao-light.svg">
    <img alt="Fragmentação: a review é dividida via LLM + Prompt em fragmentos independentes contendo resumo, categoria (ABSA ou DEV), tópico e score" src="assets/fragmentacao-light.svg" width="550">
  </picture>
</p>


* **Categoria:**
  * **ABSA:** Analisa o sentimento dos jogadores com base nos aspectos do jogo (IA, mapa, conteúdo, performance, bugs, multiplayer, etc.).
  * **DEV:** Todo relato de problema que possui algum tipo de causador identificado.
* **Tópico:** IA, conteúdo, balanceamento, bugs, multiplayer, transparência, sugestões e outros tópicos. 
* **Score:** Polaridade associada ao fato isolado (1, -1 ou 0).

> O relato é normalizado para otimizar a criação dos embeddings que serão usados na classificação. Categoria, tópico e score serão os campos que vão filtrar o vectorDB.

## Classificação:
Para entender melhor o processo de classificação, dividimos o fluxo em três pilares: **assuntos conhecidos**, **assuntos desconhecidos** e a **atuação do Vector DB**.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/classificacao-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/classificacao-light.webp">
    <img alt="Classificação: fragmentos novos são embedados, comparados ao VectorDB e seguem para Gold e Cofre de embeddings (problema conhecido) ou para o RAG (problema desconhecido)" src="assets/classificacao-light.webp" width="830">
  </picture>
</p>

### Observações

* **Vetorização:** Na classificação, o resumo do fragmento é transformado em *embedding*.
* **Necessidade de filtro:** Sem filtrar o *vector DB*, um fragmento sobre "conteúdo" seria comparado com outro de "sugestão", gerando erros. Cada *review* deve ser comparada apenas com referências da mesma combinação de **categoria**, **tópico** e **score** no *vector DB*.
* **Gargalo individual:** Consultar o banco para cada fragmento isolado deixa o fluxo lento — 1.000 *reviews* exigiriam 1.000 filtragens separadas. Para isso, é necessário fazer uma filtragem e cálculo em lote.
* **Cálculo em lote:** Agrupamos os fragmentos com a mesma combinação de **categoria**, **tópico** e **score**. O *vector DB* é filtrado uma única vez por combinação, comparando todo o grupo de uma vez contra as referências equivalentes.

### Como funciona o cálculo?

Ao entrar no cálculo, o fragmento é comparado com referências já classificadas no *vector DB*. Se houver alta proximidade semântica dentro da mesma combinação de metadados (**categoria**, **tópico** e **score**), ele herda o `resume_id` existente.

> **O que é `resume_id`?**  
> É o identificador único de um resumo de problema, agrupando relatos sobre o mesmo assunto mesmo quando escritos de formas diferentes. Assim, caso seja necessário alterar a descrição de um problema no futuro, basta atualizá-la diretamente na tabela dimensão de `resume_id`.

### Caminhos: Assuntos Conhecidos e Desconhecidos

* **Assunto Conhecido (Caminho Rápido):** Quando o fragmento apresenta alta proximidade semântica com uma referência já classificada, ele herda o `resume_id` existente e apenas atualiza as métricas daquele problema (por exemplo, elevando um problema de conteúdo de 10 para 15 ocorrências).
* **Assunto Desconhecido (Caminho via RAG):** Quando não há proximidade semântica segura com nenhuma referência, o fragmento segue para o fluxo de RAG, que resgata as *reviews* mais próximas dentro da mesma combinação de metadados (**categoria**, **tópico** e **score**) como contexto para gerar um novo `resume_id`.
* **Retroalimentação do Vector DB:** O novo `resume_id` gerado é salvo no banco vetorial como referência, garantindo que os próximos fragmentos sobre o mesmo assunto entrem diretamente pelo caminho rápido.
