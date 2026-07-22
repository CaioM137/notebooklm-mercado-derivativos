# 📚 Mercado de Derivativos

Projeto desenvolvido como parte do desafio **"Criando um Mini Guia de Estudos com NotebookLM"**, proposto no **Bootcamp Bradesco + DIO**.

---

## 🎯 Contexto e Objetivos

Escolhi o tema **Mercado de Derivativos** por ser um assunto do universo financeiro pouco explorado por iniciantes, mas de grande relevância para quem deseja compreender estratégias mais avançadas de investimento e proteção patrimonial.

**Objetivo:** ter um melhor entendimento do mundo financeiro para futuras aplicações comerciais — compreendendo o que são derivativos, como funcionam suas principais modalidades (termo, futuro, opções e swaps), quais riscos envolvem esse mercado e como usar a IA (via NotebookLM) como ferramenta de estudo ativo, curadoria de fontes e organização do conhecimento.

---

## 📚 Fontes Utilizadas

1. [Derivativos Financeiros — Maryse Farhi (Unicamp)](https://www.eco.unicamp.br/images/arquivos/artigos/495/04-MaryseFarhi.pdf)
2. [Mercado de Derivativos — PUC-Rio (Maxwell)](https://www.maxwell.vrac.puc-rio.br/33000/33000.PDF)
3. [Caderno 9 — Mercado de Derivativos (CVM)](https://www.gov.br/investidor/pt-br/educacional/publicacoes-educacionais/cadernos/cvm-caderno-9.pdf)
4. [Vídeo explicativo sobre Mercado de Derivativos (YouTube)](https://www.youtube.com/watch?v=9dnGggR2u4o)

---

## 🧠 Engenharia de Prompts e "Cicatrizes"

> Abaixo estão documentados os prompts elaborados, as respostas obtidas no NotebookLM e as observações de ajuste (troubleshooting) feitas ao longo da conversa.

### Prompt 1 — Diferenças entre mercado a termo e futuro
> Quais as principais diferenças entre os mercados a termo e futuro?

**Resposta:** As principais diferenças estão nos **ajustes diários** (existentes apenas no mercado futuro), no **local de negociação** (futuro é exclusivo de bolsa; termo pode ser bolsa ou balcão) e na **padronização/liquidez** (contratos futuros são padronizados, os a termo podem ter liquidação antecipada). Ambos usam margem de garantia e impõem obrigação às duas partes — diferente das opções, onde o comprador tem apenas o direito, não a obrigação.

🔧 **Ajuste feito:** a resposta veio com linguagem muito técnica para quem está começando, então no prompt seguinte pedi uma versão simplificada, com analogias.

---

### Prompt 2 — Explicação simplificada de derivativos
> Explique com uma linguagem simplificada o que são derivativos, e a importância deles na criação de investimentos para renda extra. Use analogias simples do dia a dia, caso necessário.

**Resposta (resumo):** Derivativos são contratos cujo valor **deriva** do preço de outro ativo (o "ativo objeto"). A IA usou duas analogias: o **seguro de carro** (você paga um prêmio para se proteger de uma variação) e o **sinal de uma casa** (com pouco dinheiro você trava um preço e pode lucrar proporcionalmente mais se o valor subir — a lógica da **alavancagem**). Para o pequeno investidor, servem para acelerar ganhos, mas exigem estratégia e consciência dos riscos.

---

### Prompt 3 — Perfil de quem investe em derivativos
> Na prática, derivativos são para quem já detém determinado conhecimento para investimentos, quem já tem reserva de emergência? São investimentos "perigosos"?

**Resposta:** Sim — são instrumentos avançados e podem ser perigosos para iniciantes, principalmente pela alavancagem, que pode gerar perdas superiores ao capital investido. São usados para **Hedge** (proteção) ou **Especulação** (busca de lucro assumindo o risco). É recomendável ter reserva de emergência e experiência prévia antes de operar.

---

### Prompt 4 — Principais riscos
> Quais são os principais riscos de investir em derivativos?

**Resposta (resumo):**
- **Risco de Alavancagem:** perdas ampliadas, podendo até gerar patrimônio líquido negativo.
- **Risco de Mercado:** alta volatilidade, risco de liquidez e de concentração.
- **Risco de Crédito:** inadimplência da contraparte (mitigado em bolsa pelas câmaras de compensação).
- **Riscos Operacional e Legal:** falhas de sistema, erro humano ou termos contratuais inválidos.

---

### Prompt 5 — Momento certo e perfis de investidores
> Qual o momento certo para investir em derivativos, e quais tipos de profissionais mais investem nesse meio?

**Resposta (resumo):** Não há uma "data certa" — o momento ideal depende da presença de **volatilidade**, de expectativas formadas sobre o mercado e, principalmente, de ter um **plano estratégico definido**. Os principais participantes são:
- **Hedgers** (produtores, industriais, exportadores/importadores, fundos de pensão) — buscam proteção;
- **Especuladores** — assumem risco em troca de lucro e dão liquidez ao mercado;
- **Arbitradores** — lucram com distorções de preço entre mercados;
- **Market Makers** — garantem liquidez constante.

---

### Prompt 6 — Compra de opções para limitar perdas
> Como funciona a compra de opções para limitar perdas?

**Resposta (resumo):** Ao comprar uma opção, o investidor paga um **prêmio** e tem o **direito** (não a obrigação) de comprar (*call*) ou vender (*put*) o ativo por um preço fixo. Se o mercado for desfavorável, ele simplesmente não exerce o direito — a perda máxima é o valor do prêmio. Uma **put** funciona como "seguro" contra queda de preço; uma **call** funciona como "teto" contra alta de preço. Diferente do mercado futuro, aqui não há ajustes diários nem risco de dívida.

⚠️ Vale reforçar: essa proteção de perda limitada vale só para quem **compra** a opção — quem **vende/lança** assume riscos maiores.

---

### Prompt 7 — Tabela comparativa (futuro, termo, opções, swap)
> Crie uma tabela comparando contratos futuros, contratos a termo, opções e swaps, destacando objetivo, nível de risco, vantagens, desvantagens e exemplos de uso.

**Resposta:**

| Característica | Contratos Futuros | Contratos a Termo | Opções | Swaps |
|---|---|---|---|---|
| **Objetivo** | Prefixar preços para proteção (hedge) ou lucro com a oscilação de ativos em data futura. | Garantir um preço fixo para compra/venda futura, visando a entrega física do bem. | Adquirir o direito (não obrigação) de comprar ou vender um ativo por um preço fixo. | Trocar o indexador de rentabilidade ou fluxo de caixa (ex: trocar Dólar por CDI). |
| **Nível de Risco** | Elevado, devido ao alto poder de alavancagem; as perdas podem superar o capital investido. | Moderado a Alto; focado principalmente no risco de crédito (inadimplência) da contraparte. | Limitado para o comprador (valor do prêmio); ilimitado para o vendedor. | Moderado, envolvendo riscos de mercado e de crédito entre as instituições. |
| **Vantagens** | Alta liquidez, transparência da bolsa (B3) e ajustes diários de lucros/perdas. | Simplicidade operacional, sem ajustes diários e com contratos personalizados às partes. | Perda máxima conhecida para o titular; flexibilidade para não exercer o contrato se desfavorável. | Estabiliza custos financeiros e permite alterar a estrutura de dívidas sem movê-las. |
| **Desvantagens** | Exige margem de garantia e pode gerar instabilidade no fluxo de caixa pelos ajustes diários. | Baixa liquidez, dificuldade de encerrar a posição antes do prazo e falta de transparência. | Pagamento de um prêmio (custo) imediato; risco elevado para quem vende (lançador). | Geralmente contratos de longo prazo; pode limitar ganhos se o novo indexador for pior. |
| **Exemplos de Uso** | Operações com boi gordo, milho ou contratos de Índice Bovespa e Dólar comercial. | Produtor de café que vende a safra a preço travado para entrega em 60 dias. | Comprar uma opção de venda (put) de ações para evitar prejuízo se o preço cair. | Empresa troca dívida atrelada ao Dólar por uma taxa fixa em Reais para evitar variação cambial. |

*[Ver planilha original](https://docs.google.com/spreadsheets/d/1pOQTBH1uuXz5t61yfZzLRLioTzLvz1wk8gXMLdjrYfs/edit?usp=sharing)*

---

### Prompt 8 — Resumo final e glossário
> Com base em todas as fontes analisadas, elabore um resumo final em até 500 palavras, seguido de um glossário com os principais termos utilizados no mercado de derivativos.

**Resposta:** ver seção [📖 Resumo Estruturado](#-resumo-estruturado) e [📘 Glossário](#-glossário) abaixo.

🔧 **Observação:** ao perceber o grau de dificuldade de entrada nesse tipo de investimento, aproveitei para pedir na sequência dicas de investimentos mais simples como porta de entrada.

---

### Prompt 9 — Investimentos como porta de entrada
> Sendo que Derivativos é um degrau mais elevado de investimento, cite alguns métodos que oferecem menos riscos e que podem ser usados como passe de entrada para derivativos.

**Resposta (resumo):**
- **Renda Fixa** (ponto de partida): Tesouro Selic, CDB, LCI/LCA;
- **Renda Variável convencional**: Ações e Fundos Imobiliários (FIIs), sem alavancagem;
- **Porta de entrada nos derivativos**: compra de opções (prejuízo limitado ao prêmio) e minicontratos (versões reduzidas dos contratos futuros, voltadas à pessoa física).

---

### Prompt 10 — Tabela de prós, contras e risco de investimentos de alto risco
> Crie uma tabela com os prós e contras de investimentos de alto risco, e com uma margem segura de investimento para cada um. Classifique de 1 (risco de fácil recuperação) a 10 (alto risco, perdas consideráveis).

**Resposta:**

| Tipo de Investimento | Prós | Contras | Margem Segura de Investimento | Risco (1–10) |
|---|---|---|---|---|
| **Criptomoedas** | Alto potencial de valorização exponencial; independência de bancos centrais; mercado 24/7 e alta liquidez. | Extrema volatilidade; ausência de regulação centralizada e lastro físico; risco de ataques cibernéticos ou perda de chaves. | Alocação de pequena parcela do patrimônio, uso de carteiras seguras (cold wallets) e estratégias de HODL ou stablecoins. | 10 |
| **Derivativos (Geral)** | Possibilidade de altos ganhos por alavancagem, transferência de risco de preço e gestão de risco (hedge). | Alta volatilidade e complexidade técnica; risco de perdas superiores ao capital investido. | Hedge para fixar preços antecipadamente, depósitos de garantia e opções *out of the money*. | 9 |
| **Opções (Derivativos)** | Flexibilidade estratégica; direito sem obrigação para o titular; perda limitada ao prêmio pago. | Risco de perda total do prêmio se a opção não for exercida; obrigação ilimitada para o lançador. | Compra de puts para proteger carteiras contra desvalorização, ou pagamento de prêmio para garantir teto/piso de preço. | 9 |
| **Mercado Futuro** | Alta liquidez e padronização; permite travar preços futuros e proteção contra oscilações. | Necessidade de margens de garantia e ajustes diários com desembolso imediato; risco de perdas por alavancagem. | Contratos futuros para prefixar preços de venda/compra, transferindo o risco para especuladores. | 8 |
| **Moedas (Dólar)** | Proteção contra desvalorização cambial e alta liquidez internacional. | Dependência de políticas macroeconômicas globais e volatilidade cambial. | Hedge cambial via contratos futuros ou mini-contratos. | 8 |
| **Ações** | Potencial de valorização, dividendos e liquidez em bolsa. | Alta volatilidade baseada em expectativas econômicas; risco de desvalorização rápida. | Diversificação, análise fundamentalista e uso de opções de venda como seguro contra quedas. | 7 |
| **Commodities** | Ativos reais com demanda global; proteção (hedge) contra inflação. | Sujeito a clima, safras, riscos geopolíticos e custos de armazenagem/transporte. | Hedge agrícola/industrial via contratos futuros ou a termo. | 7 |
| **Derivativos (Swap)** | Proteção contra oscilações de indexadores; estabilização de custos financeiros. | Risco de crédito da contraparte; complexidade contratual; pode limitar ganhos em cenários favoráveis. | Contratos de swap para trocar indexadores e garantir poder de compra futuro. | 7 |
| **Derivativos (Termo)** | Trava preços de compra/venda futura, garantindo previsibilidade de custos. | Obrigatoriedade de honrar o contrato independentemente da variação de preço até o vencimento. | Hedge para garantir preço de ativos físicos ou financeiros, comum no agronegócio. | 6 |

*[Ver planilha original](https://docs.google.com/spreadsheets/d/1UnkMYNpzhxPVkVNa4hoYQ7emK3Bn8iaTK7mjwrrs0ho/edit?usp=sharing)*

---

## 📖 Miniguia de Estudo

### 📖 Resumo Estruturado

Os derivativos são instrumentos financeiros cujos preços derivam do valor de ativos subjacentes (físicos, como café e soja, ou financeiros, como dólar e taxas de juros). Surgiram para oferecer proteção contra a volatilidade de preços e evoluíram para permitir estratégias sofisticadas de investimento.

O mercado é sustentado por dois papéis principais: o **hedger**, que usa o derivativo como seguro contra oscilações adversas, e o **especulador**, que assume esse risco em busca de lucro, provendo liquidez ao sistema. Há ainda o **arbitrador**, que lucra com distorções temporárias de preço entre mercados diferentes.

As principais modalidades são:
- **Mercado a Termo:** compromisso de compra/venda futura, liquidado apenas no vencimento, geralmente customizado entre as partes.
- **Mercado Futuro:** semelhante ao termo, mas padronizado, negociado em bolsa e com **ajuste diário** de ganhos e perdas.
- **Opções:** dão ao comprador o **direito** (não a obrigação) de comprar (*call*) ou vender (*put*) por um preço fixo, mediante pagamento de um **prêmio**.
- **Swaps:** troca de fluxos de rentabilidade entre dois indexadores (ex.: variação cambial por taxa CDI).

O grande atrativo — e maior risco — desses instrumentos é a **alavancagem**: movimentar grandes valores com uma pequena margem de garantia. Se o mercado for favorável, os ganhos são multiplicados; se for contrário, as perdas podem superar o capital investido. Para reduzir o risco de crédito, a bolsa utiliza **câmaras de compensação (clearings)**, que atuam como contraparte garantidora das operações.

### 📘 Glossário

| Termo | Definição |
|---|---|
| **Ajuste Diário** | Liquidação financeira diária de lucros e prejuízos no mercado futuro. |
| **Alavancagem** | Movimentar valor financeiro superior ao capital disponível, usando margem de garantia. |
| **Ativo-Objeto (Subjacente)** | Bem ou índice que determina o valor do contrato derivativo. |
| **Call** | Opção de compra. |
| **Clearing (Câmara de Compensação)** | Entidade que registra, compensa e garante a liquidação das operações. |
| **Hedge** | Estratégia de proteção contra variação de preços. |
| **Lançador** | Vendedor de uma opção, que assume a obrigação caso o titular a exerça. |
| **Margem de Garantia** | Depósito exigido pela bolsa para garantir o cumprimento do contrato. |
| **Preço de Exercício (Strike)** | Preço fixado em contrato pelo qual a opção pode ser exercida. |
| **Prêmio** | Valor pago pelo comprador de uma opção para adquirir o direito de exercício. |
| **Put** | Opção de venda. |
| **Titular** | Comprador de uma opção, detentor do direito de exercício. |

### ♻️ Prompts Reutilizáveis

Prompts que podem ser adaptados para revisar este ou outros temas financeiros no NotebookLM:

1. `Explique de forma simplificada o que é [tema], usando analogias do dia a dia.`
2. `Quais são os principais riscos de [tema]? Liste por categoria.`
3. `Crie uma tabela comparando [X, Y, Z], destacando objetivo, risco, vantagens, desvantagens e exemplos de uso.`
4. `Com base em todas as fontes analisadas, elabore um resumo de até 500 palavras sobre [tema], seguido de um glossário dos principais termos.`
5. `Quais investimentos/estratégias oferecem menor risco e podem servir como porta de entrada para [tema]?`

---

## 📸 Demonstração

### NotebookLM

**Fontes adicionadas**

![Fontes do NotebookLM](assets/fontes.png)

**Exemplo de interação**

![Prompt e resposta](assets/prompts.png)

![Prompt e resposta](assets/prompts2.png)

**Demonstração em vídeo**

O repositório também contém um vídeo demonstrando a utilização do NotebookLM durante o desenvolvimento deste projeto.

📹 **Arquivo:** `assets/demonstracao.anydesk`

---

## 💬 Conclusão

O estudo sobre derivativos mostrou que esse é um segmento mais avançado do mercado financeiro, indicado principalmente para investidores que já possuem conhecimento sobre investimentos e uma boa gestão financeira. Embora também possam ser utilizados por pessoas físicas, seu uso é bastante comum por empresas, produtores rurais e investidores profissionais, principalmente para proteção contra oscilações de preços (hedge).

Outro aprendizado importante foi compreender que derivativos não devem ser vistos como uma das primeiras alternativas para quem busca gerar renda extra. Antes de investir nesse mercado, é recomendável construir uma base sólida, com educação financeira, reserva de emergência e experiência em investimentos de menor risco. Além disso, ficou evidente que o potencial de retorno está diretamente acompanhado por um nível elevado de risco: dependendo da estratégia utilizada, perdas significativas podem ocorrer em um curto período.

Por fim, o NotebookLM demonstrou ser uma ferramenta eficiente para organizar diferentes fontes de informação, comparar conteúdos e aprofundar o aprendizado por meio da engenharia de prompts, facilitando a construção de um material de estudo claro e estruturado.

---

## 🛠️ Ferramentas Utilizadas

- NotebookLM
- GitHub
- Markdown

---

## 📄 Licença

Projeto desenvolvido para fins educacionais durante o **Bootcamp Bradesco + DIO**.
