# A Casa Sempre Ganha

Jogo de tabuleiro educativo sobre o design persuasivo das plataformas de apostas on-line (bets). O projeto tem uma versão impressa, que é a principal, e uma versão web que roda no navegador.

**Versão web:** https://anajuliabonfim.github.io/a-casa-sempre-ganha-tabuleiro/

Desenvolvido na disciplina de Leitura e Produção de Texto I do curso de Ciência da Computação da Universidade Estadual da Paraíba (UEPB), Campus VII, em 2026.

---

## Sobre o jogo

Cada jogador assume o papel de designer de um aplicativo de apostas. Para ganhar moedas, precisa usar truques de interface, como bônus de boas-vindas, notificações de madrugada e "quase ganhou". Cada truque usado obriga o jogador a ler em voz alta o caso real de uma pessoa prejudicada pelas apostas.

A proposta é levar o público leigo a reconhecer esses padrões de design e a refletir sobre a responsabilidade ética de quem cria tecnologia.

O jogo é baseado no artigo:

> MARQUES, Daniel; FALCÃO, Thiago. Design persuasivo e mediação tecnológica em plataformas digitais de apostas: práticas e dilemas éticos de designers e desenvolvedores. **Arcos Design**, Rio de Janeiro, v. 19, n. 1, e93891, 2026. DOI: [10.12957/arcosdesign.2026.93891](https://doi.org/10.12957/arcosdesign.2026.93891)

| | |
|---|---|
| Jogadores | 2 a 6 |
| Idade | a partir de 14 anos |
| Duração | 30 a 40 minutos |
| Componentes | 1 tabuleiro, 108 cartas (24 truques, 48 pessoas afetadas, 16 recados do chefe, 16 pausas, 4 de fim do ano), 6 peões, 1 dado e 136 moedas |

## Regras

1. Cada jogador começa com 3 moedas, com o peão na casa de início.
2. Na sua vez, o jogador lança o dado e anda as casas.
3. **Truque:** tira uma carta e escolhe.
   - **Usar:** recebe as moedas da carta e lê em voz alta uma pessoa afetada, que fica à sua frente.
   - **Recusar:** paga 1 moeda.
4. **Chefe:** lê o recado e cumpre o que ele manda.
5. **Pausa:** todos respondem à pergunta em uma frase.
6. Quando um peão chega à última casa, o grupo lê as 4 cartas de fim do ano. Elas revelam quem ganhou e explicam o artigo e o contexto das apostas no Brasil.

---

## Tecnologia

A versão web é um único arquivo `index.html`, sem dependências, sem etapa de build e sem servidor.

| Camada | Uso |
|---|---|
| HTML | Estrutura: tabuleiro, dado, placar e janela de carta |
| CSS | Layout responsivo, cores por tipo de carta e animações |
| JavaScript | Estado da partida, regras, sorteios e interação |
| SVG | Ilustrações das cartas de truque, desenhadas em código |
| GitHub Pages | Hospedagem |

### Arquitetura

O código separa **conteúdo** de **regras**. Isso permite trocar ou adicionar cartas sem mexer na lógica do jogo.

**Conteúdo.** Todas as cartas ficam em um objeto `DATA`, organizado por tipo:

```js
// truque: [nome, moedas, o que o app faz, por que é um truque]
["Bônus de boas-vindas", 2, "Promete R$ 100 se você depositar R$ 20.", "As regras escondidas quase nunca deixam você sacar."]

// pessoa afetada: [título, quem é, o que aconteceu, fonte]
["Perdeu o carro e o casamento", "Técnico de segurança, Minas Gerais", "Perdeu R$ 39 mil em uma semana...", "Rádio Itatiaia"]
```

**Tabuleiro.** A trilha é uma sequência de letras, uma por casa (`S` início, `T` truque, `C` chefe, `P` pausa, `E` fim):

```js
const SEQ = ["S", ..."TTTTTTCTTPTCTTPTCTTPTCTTPTCT", "E"];
```

**Estado.** Cada jogador é um objeto, e a partida é a lista desses objetos mais as pilhas de cartas:

```js
{ nome: "Ana", pos: 0, moedas: 3, pessoas: [], recusou: 0 }
```

**Pilhas.** As cartas são embaralhadas com o algoritmo de Fisher-Yates. Quando uma pilha acaba, ela é embaralhada de novo:

```js
const embaralha = a => {
  a = [...a];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
};
```

**Efeitos.** Cada recado do chefe é uma função que altera o estado da partida:

```js
"Corte de bônus": () => J.forEach(p => p.moedas = Math.max(0, p.moedas - 1)),
```

---

## Como criar um jogo parecido

Este repositório pode servir de base para outros jogos educativos de tabuleiro, sobre qualquer tema. O processo usado aqui foi este:

1. **Defina a ideia central.** Resuma em uma frase o que o jogador deve entender ao final. Aqui: *aplicativos de aposta são projetados para prender, e quem os projeta é pressionado a fazer isso.*
2. **Transforme a ideia em uma decisão.** A mecânica principal deve obrigar o jogador a escolher algo ligado ao tema. Aqui, usar ou recusar um truque, trocando lucro por dano a alguém.
3. **Prototipe no papel.** Teste com cartas escritas à mão antes de qualquer design ou código. Regras confusas e cartas ambíguas aparecem logo nas primeiras partidas.
4. **Centralize o conteúdo.** Escreva todas as cartas em uma estrutura única (planilha ou objeto JSON), com os mesmos campos para cada tipo.
5. **Dimensione as pilhas.** Simule muitas partidas para saber quantas cartas de cada tipo saem com o número máximo de jogadores. Neste projeto, milhares de partidas simuladas mostraram que 24 cartas de pessoa afetada não bastavam para 6 jogadores, e o número passou para 48.
6. **Desenhe para quem nunca jogou.** Use uma cor e um símbolo por tipo de carta, os mesmos no tabuleiro e nas cartas, com textos curtos e ilustrações onde o texto sozinho não basta.
7. **Implemente a versão web.** Reaproveite o mesmo conteúdo da versão impressa, com o estado da partida e as regras separados das cartas.

Para adaptar este código, edite o objeto `DATA` e a constante `SEQ` no `index.html`. Truques, pessoas e pausas novos funcionam sem outras alterações. Um recado do chefe novo precisa também de uma função de efeito com o mesmo título.

## Executar localmente

Não é preciso instalar nada. Baixe o repositório e abra o `index.html` no navegador.

```bash
git clone https://github.com/anajuliabonfim/a-casa-sempre-ganha-tabuleiro.git
cd a-casa-sempre-ganha-tabuleiro
open index.html   # no Windows: start index.html
```

## Publicar no GitHub Pages

1. Envie o `index.html` para um repositório público.
2. Em **Settings > Pages**, selecione a branch `main` e a pasta `/ (root)`.
3. Depois de um ou dois minutos, o site fica disponível em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

---

## Créditos

**Equipe:** Ana Júlia Bonfim, Gabriela Nóbrega, Kédynna Dantas e Manoel Medeiros.
**Orientação:** Prof.ª Suéllen Rodrigues Ramos da Silva, Leitura e Produção de Texto I, UEPB Campus VII.

**Pessoas afetadas:** todos os casos são reais e foram noticiados pela imprensa (g1, BBC News Brasil, Folha de S.Paulo, Agência Brasil, Agência Pública, entre outros). Os nomes foram omitidos, e cada carta indica a fonte.

**Contexto:** a Medida Provisória nº 1.394, de 25 de setembro de 2026, proibiu as apostas de quota fixa no Brasil. A proibição ainda depende de aprovação do Congresso Nacional.

Se você ou alguém próximo tem problemas com apostas, procure ajuda. Os Jogadores Anônimos oferecem grupos de apoio gratuitos, e os CAPS do SUS atendem esses casos.
