# Microeconomia III — Guia de Estudos: Lista 5

**Insper · 2026/S1 · Prof. Isabela Brandão Furtado**

Repositório de estudo focado na **Lista 5** de Microeconomia III, cobrindo Jogos Repetidos, Barganha e Equilíbrio Perfeito Bayesiano.

---

## O que é este repositório?

Material de estudo gerado a partir das aulas e da Lista 5 da disciplina. Inclui:

- **Guia de estudos interativo** (`guia_de_estudos.html`) — abre direto no navegador
- **Slides das aulas** em formato `.txt` (Aulas 1–24)

---

## Conteúdo explorado

### Revisão Geral (base necessária)
- Equilíbrio de Nash em jogos simultâneos
- Estratégias dominantes e dominadas
- Forma extensiva (árvore de decisão) e subjogos
- Indução retroativa
- Equilíbrio Perfeito em Subjogos (EPS / SPE)

### Tópico 1 — Jogos Repetidos Finitos
- Efeito fim-de-jogo (backward induction)
- Jogo-base com 1 EN → único EPS = jogar NE em todo período
- Jogo-base com 2+ EN → mecanismo *carrot-and-stick* (cenoura e castigo)
- Sustentabilidade de cooperação com fator de desconto δ

### Tópico 2 — Jogos Infinitamente Repetidos e Fator de Desconto δ
- Payoff descontado: `U = k / (1 − δ)`
- Estratégia **Grim Trigger**: coopera; se desviar, puna para sempre
- Punição por **T períodos** e comparação com grim trigger
- Intuição: punição mais longa → δ mínimo menor
- Estratégia **Tit-for-Tat** e por que não é sempre EPS

### Tópico 3 — Barganha (Ultimatum Game)
- Jogo do Ultimato (1 período): quem propõe fica com tudo
- Barganha com 2 períodos (ofertas alternadas) com desconto δ
- Barganha com T → ∞: divisão 1/(1+δ) e δ/(1+δ)
- Convergência para divisão igualitária quando δ → 1

### Tópico 4 — Equilíbrio Perfeito Bayesiano (EPB)
- Jogos com informação incompleta: "Natureza" sorteia tipos
- Regra de Bayes para atualização de crenças
- Três tipos de equilíbrio: **separador**, **juntador (pooling)**, **híbrido**
- Aplicação: modelo de sinalização no mercado de trabalho (Spence)
- Aplicação: Prestadora Confiável vs. Não-confiável

---

## Gabarito da Lista 5

O guia HTML inclui resolução completa e comentada de todas as 6 questões:

| Questão | Tema | Resultado principal |
|---------|------|---------------------|
| Q1 | Jogo repetido 2 períodos | 2 NE → cooperação (A,α) sustentável com δ ≥ 3/4 |
| Q2 | Jogo repetido 3× e ∞ | Único NE → (B,R) em 3 períodos; δ ≥ 1/5 para (M,C) |
| Q3 | Dilema c/ punição T períodos | δ(T=1) = 1/3 > δ(T=2) ≈ 0.264 |
| Q4 | Medicamento (jogo repetido) | EPS único-estágio: (R, Não compra); δ ≥ 5/8 para qualidade boa |
| Q5 | Ultimato (pizza) | EPS: J1 propõe ficar com tudo; J2 aceita |
| Q6 | EPB: Prestadora/Contratante | Pooling: contrata se p > 1/2; não contrata se p < 1/2 |

---

## Como usar o guia

1. Baixe ou clone o repositório
2. Abra `guia_de_estudos.html` em qualquer navegador (Chrome, Firefox, Edge)
3. Navegue pelos tópicos pelo índice no topo
4. Use a **cola rápida** no final para revisão rápida antes da prova

---

## Estrutura dos arquivos

```
├── guia_de_estudos.html         # Guia principal (abrir no navegador)
├── README.md                    # Este arquivo
├── Micro3_Aula_1_...txt         # Aulas em texto
├── Micro3_Aula_2_...txt
│   ...
├── Micro3_Aulas_9e10_...txt
├── Micro3_Aula_16_...txt        # EPS em jogos sequenciais
├── Micro3_Aula_17_...txt        # EPS com informação imperfeita
├── Micro3_Aula_19_...txt        # Jogos repetidos (início)
├── Micro3_Aula_20_...txt        # Jogos infinitamente repetidos
├── Micro3_Aula_21_...txt        # Tit-for-tat e Barganha
├── Micro3_Aula_22_...txt        # Jogos Bayesianos
├── Micro3_Aula_23_...txt        # Seleção adversa
├── Micro3_Aula_24_...txt        # EPB e sinalização
└── Micro3_Lista5_v2.txt         # Enunciado da Lista 5
```
