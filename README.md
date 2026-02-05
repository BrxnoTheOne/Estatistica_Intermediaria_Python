# 📊 Estudo Amostral do Rendimento dos Chefes de Domicílio no Brasil

## 📌 Resumo Executivo

Este projeto teve como objetivo planejar uma **pesquisa de campo para estimar a renda média dos chefes de domicílio no Brasil**, considerando restrições reais de **orçamento (R$ 150.000)**, **prazo** e **precisão estatística**.

A partir de uma amostra inicial, foram estimadas a **média** e a **variabilidade da renda**, utilizadas para dimensionar o **tamanho da amostra**, o **custo da pesquisa** e a **margem de erro** sob diferentes níveis de confiança.

Os resultados mostraram que:
- Um nível de confiança de **99%** é estatisticamente desejável, porém **financeiramente inviável**.
- O uso integral do orçamento permite atingir um **nível de confiança de 98%**, com **margem de erro de 9,62% da média**, atendendo ao requisito do cliente.
- Reduções adicionais na margem de erro implicam **aumentos quadráticos no custo**, tornando cenários mais rigorosos inviáveis.

Conclui-se que a solução proposta equilibra **rigor estatístico e viabilidade econômica**, representando a **opção ótima** dentro das restrições do projeto.



---

# 📌 Contexto do Projeto
Este projeto foi desenvolvido com o objetivo de **planejar estatisticamente uma pesquisa de campo** para estimar o **rendimento médio dos chefes de domicílio no Brasil**, considerando **restrições reais de negócio**, como:

- ⏱️ Prazo de entrega: **2 meses**
- 💰 Orçamento máximo: **R$ 150.000**
- 🎯 Precisão desejada: **margem de erro ≤ 10% da média**
- 💵 Custo por entrevista: **R$ 100 por indivíduo**

O foco do projeto não foi apenas calcular estatísticas, mas **tomar decisões baseadas em dados**, equilibrando **precisão estatística, custo e viabilidade** — exatamente como em um projeto real de Data Science.

---

## 🧠 O que eu aprendi com este projeto

Durante o desenvolvimento, consolidei e aprofundei conceitos fundamentais de **estatística inferencial aplicada**, como:

- Diferença entre **parâmetro populacional** e **estimativa amostral**
- O papel da **média** e do **desvio-padrão** no planejamento amostral
- O que realmente significa:
  - **Nível de confiança**
  - **Intervalo de confiança**
  - **Margem de erro**
- Como o **tamanho da amostra** cresce:
  - Quando aumentamos o nível de confiança
  - Quando reduzimos a margem de erro
- Por que o custo de uma pesquisa cresce de forma **quadrática** ao reduzir o erro
- Como justificar decisões estatísticas **em linguagem de negócio**

Além disso, aprendi a:
- Traduzir um enunciado longo em **problemas estatísticos bem definidos**
- Questionar soluções “padrão” (90%, 95%, 99%) e **otimizar dentro de restrições**
- Defender tecnicamente escolhas como **níveis de confiança intermediários (ex: 98%)**

---

## 📁 Dataset Utilizado
Foi utilizado um dataframe (`df`) contendo informações socioeconômicas, como:

- Renda
- Idade
- Altura
- Sexo
- Cor
- Anos de estudo
- Unidade da Federação (UF)

Esse conjunto de dados foi tratado como uma **proxy da população**, servindo de base para simular e planejar a pesquisa real.

---

## 🧪 Metodologia Geral

- **Amostragem Aleatória Simples**
- Inferência para a **média populacional**
- Uso da **distribuição normal** (amostras grandes)
- Planejamento amostral baseado em:
  - Margem de erro relativa
  - Nível de confiança
  - Custo por observação

---

## 🔎 Etapas do Projeto

### 🔹 Questão 1 — Amostra Inicial
- Foi realizada uma amostragem aleatória simples com **200 indivíduos**
- Objetivo:
  - Estimar a **média amostral da renda**
  - Estimar o **desvio-padrão amostral**
- Esses valores serviram como **insumo para todo o restante do projeto**

📌 Aprendizado:
> Sem uma boa estimativa inicial da variabilidade, não é possível planejar uma pesquisa confiável.

---

### 🔹 Questão 2 — Tamanho da Amostra
- Foi fixada uma **margem de erro de 10% da média**
- Foram calculados os tamanhos de amostra necessários para:
  - 90%
  - 95%
  - 99% de confiança

📌 Aprendizado:
> A margem de erro foi mantida fixa; o que mudou foi o nível de confiança — e isso impacta diretamente o tamanho da amostra.

---

### 🔹 Questão 3 — Custo da Pesquisa
- Com base no custo de R$ 100 por entrevista:
  - Foram estimados os custos para cada nível de confiança
- Constatou-se que:
  - 99% de confiança ultrapassa o orçamento disponível

📌 Aprendizado:
> Nem sempre a solução estatisticamente “melhor” é financeiramente viável.

---

### 🔹 Questão 4 — Intervalo de Confiança
- Foi identificado que o **maior nível de confiança viável** era **98%**
- Utilizando todo o orçamento (1.500 entrevistas):
  - Foi construído um **intervalo de confiança para a média da renda**

📌 Aprendizado:
> Intervalo de confiança é um **resultado numérico**, enquanto nível de confiança é uma **propriedade do método**.

---

### 🔹 Questão 5 — Margem de Erro Real
- Com:
  - 98% de confiança
  - 1.500 entrevistas
- A margem de erro obtida foi:
  - **R$ 188,90**
  - **9,62% da média**

📌 Aprendizado:
> A redução da margem de erro ocorreu principalmente pelo **aumento do tamanho da amostra**, não pelo aumento do nível de confiança.

---

### 🔹 Questão 6 — Cenário Alternativo
- Foi analisado um cenário mais rigoroso:
  - 95% de confiança
  - Margem de erro de 5% da média
- Resultado:
  - Exigiria uma amostra muito maior
  - **Custo final ultrapassaria o orçamento**

📌 Aprendizado:
> Reduzir a margem de erro pela metade **quadruplica aproximadamente o custo**.

---

## 🧩 Perguntas Importantes que Surgiram no Processo
Ao longo do projeto, surgiram questionamentos essenciais, como:

- “Os valores de z dependem do tamanho do dataset?”
- “Podemos usar níveis de confiança intermediários como 96%, 97% ou 98%?”
- “O que realmente reduz a margem de erro: confiança ou tamanho da amostra?”
- “Qual é a diferença prática entre nível de confiança e intervalo de confiança?”

Essas perguntas foram fundamentais para aprofundar o entendimento e evitar erros conceituais comuns.

---

## ✅ Conclusão Final
O projeto demonstrou que é possível:

- Planejar uma pesquisa estatisticamente sólida
- Atender às restrições de orçamento
- Maximizar o nível de confiança
- Justificar tecnicamente todas as decisões

📌 **Solução recomendada:**
- **98% de nível de confiança**
- **Margem de erro < 10%**
- **Custo total dentro de R$ 150.000**

---

## 🧠 Insight Final
> Estatística aplicada não é apenas cálculo — é **tomada de decisão sob restrições reais**.

---


📍 **Status do Projeto:** Concluído  
📈 **Nível:** Data Science — Estatística Inferencial Aplicada
