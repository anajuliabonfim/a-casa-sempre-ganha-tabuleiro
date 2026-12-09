# A Casa Sempre Ganha

Jogo de tabuleiro sobre os truques de design das plataformas de apostas (as bets). Feito para a disciplina de Leitura e Produção de Texto I, no curso de Ciência da Computação da UEPB, Campus VII (Patos, PB), em 2026.

**Jogar a versão digital:** https://anajuliabonfim.github.io/a-casa-sempre-ganha-tabuleiro/

> O jogo principal é **de papel**: tabuleiro, cartas, moedas e peões impressos. Este site é a versão digital, feita como extra pra quem quiser jogar pelo celular.

---

## Sumário

1. [O que é o jogo](#1-o-que-é-o-jogo)
2. [Como jogar](#2-como-jogar)
3. [Como um estudante de P1 faria um jogo desses](#3-como-um-estudante-de-p1-faria-um-jogo-desses)
4. [Como o site funciona por dentro](#4-como-o-site-funciona-por-dentro)
5. [Como publicar no GitHub Pages](#5-como-publicar-no-github-pages)
6. [Créditos e fontes](#6-créditos-e-fontes)

---

## 1. O que é o jogo

Cada jogador é **designer de um aplicativo de apostas**. Ganha quem tiver mais moedas no fim do ano. Pra ganhar moedas, você usa truques no app, como bônus de boas-vindas, notificação de madrugada e "quase ganhou". Só que **cada truque prejudica alguém**. Quando você usa um, tem que ler em voz alta o caso real de uma pessoa afetada.

O jogo foi baseado no artigo:

> MARQUES, Daniel; FALCÃO, Thiago. Design persuasivo e mediação tecnológica em plataformas digitais de apostas: práticas e dilemas éticos de designers e desenvolvedores. **Arcos Design**, Rio de Janeiro, v. 19, n. 1, e93891, 2026. DOI: [10.12957/arcosdesign.2026.93891](https://doi.org/10.12957/arcosdesign.2026.93891)

Os autores entrevistaram pessoas que criam plataformas de apostas. Elas contaram que sabem que os truques prendem quem aposta, mas que é difícil dizer não por causa de chefes e metas. Por isso o jogo coloca você **no lugar de quem cria o app**, e não no de quem aposta.

## 2. Como jogar

| | |
|---|---|
| Jogadores | 2 a 6 |
| Idade | a partir de 14 anos |
| Duração | uns 30 a 40 minutos com 6 pessoas |
| Componentes | 1 tabuleiro, 24 truques, 48 pessoas afetadas, 16 recados do chefe, 16 pausas, 4 cartas de fim do ano, 6 peões, 1 dado, 136 moedas |

1. Cada jogador começa com 3 moedas e o peão no INÍCIO.
2. Na sua vez, jogue o dado e ande.
3. **Casa vermelha (truque):** tire uma carta de truque e escolha.
   - **Usar:** ganhe as moedas da carta e leia em voz alta 1 pessoa afetada. Ela fica na sua frente.
   - **Recusar:** pague 1 moeda.
4. **Casa amarela (chefe):** leia o recado e cumpra.
5. **Casa roxa (pausa):** todo mundo responde a pergunta em uma frase.
6. Quando alguém chega no FIM, leiam as 4 cartas de fim do ano, em ordem. Elas mostram quem ganhou e explicam o artigo e a situação das bets no Brasil.

---

## 3. Como um estudante de P1 faria um jogo desses

Essa parte é um passo a passo pra quem está no primeiro período e quer fazer algo parecido. Não precisa saber programar pra fazer a versão de papel. Pra versão digital, basta o básico de HTML, CSS e JavaScript.

### Passo 1: ler o artigo e achar UMA ideia central

Antes de pensar no jogo, leia o artigo e faça um fichamento. A pergunta que importa é: **qual é a ideia que eu quero que a pessoa leve pra casa?**

Aqui a ideia ficou assim: *"os apps de aposta são desenhados pra prender, e quem desenha sente pressão pra fazer isso"*.

Se você não consegue resumir o artigo em uma frase, o jogo vai sair confuso.

### Passo 2: transformar a ideia numa decisão

Um jogo bom faz o jogador **tomar uma decisão** que tenha a ver com o tema. Aqui a decisão é:

> **Uso o truque** (ganho moedas, mas alguém sai prejudicado) **ou recuso** (perco moeda, mas ninguém é afetado)?

É a mesma escolha que os designers entrevistados no artigo contam que enfrentam. Tudo o resto (dado, tabuleiro, chefe) existe pra deixar essa escolha mais difícil.

> **Dica:** pense em como o jogador "sente" o tema. Aqui, quem recusa os truques quase nunca ganha. Isso é de propósito: o sistema premia quem prejudica, igual na vida real. É o "a casa sempre ganha".

### Passo 3: testar no papel antes de qualquer coisa

Antes de desenhar bonito ou programar, faça um protótipo feio:

- um tabuleiro desenhado à mão numa folha;
- cartas escritas em pedacinhos de papel;
- tampinhas de garrafa como moedas.

Jogue com 2 ou 3 amigos e anote tudo o que deu errado: regra confusa, carta que ninguém entendeu, partida longa demais. **Quase todas as mudanças importantes deste jogo vieram de testes assim.** Por exemplo, a primeira casa já caía numa pergunta sobre truques antes de alguém ter visto um truque, então as 6 primeiras casas viraram todas de truque.

### Passo 4: escrever todo o conteúdo num lugar só

Coloque o texto de todas as cartas numa lista, tipo uma planilha. Cada tipo de carta tem os mesmos campos:

| Tipo | Campos |
|---|---|
| Truque | nome, moedas, o que o app faz, por que é um truque |
| Pessoa afetada | título, quem é, o que aconteceu, fonte |
| Recado do chefe | título, o que acontece |
| Pausa | pergunta |

Assim dá pra mudar um texto sem mexer no desenho nem no código. As pessoas afetadas são **casos reais** tirados de jornais, sem o nome das pessoas, e cada carta mostra a fonte.

Regra de ouro pro texto: **escreva pra alguém de 14 anos que nunca viu o jogo.** Frases curtas, sem termo técnico e sem "isso se chama dark pattern" no meio da carta.

### Passo 5: conferir se as cartas são suficientes

Uma dúvida comum: *"e se as cartas acabarem no meio do jogo?"* Dá pra responder de dois jeitos:

1. **Na mão:** jogar várias partidas com 6 pessoas e contar quantas cartas saem.
2. **Com um programinha:** escrever um código simples que "joga" milhares de partidas sozinho (rola o dado, anda, tira carta) e conta quantas cartas de cada tipo saíram.

Esse jogo foi conferido do segundo jeito, com milhares de partidas simuladas. Foi assim que dava pra ver que 24 pessoas afetadas acabavam com 6 jogadores, e o número subiu pra 48.

Se quiser tentar, a lógica em pseudocódigo é:

```
repita 4000 vezes:
    coloque 6 jogadores no início
    enquanto ninguém chegou no fim:
        jogador da vez rola o dado (1 a 6) e anda
        se caiu em truque: tira um truque e conta +1
            se usou o truque: tira uma pessoa afetada e conta +1
        passa a vez
    guarde quantas cartas de cada tipo saíram
mostre a média e o maior valor
```

### Passo 6: desenhar a versão de papel

Algumas decisões que ajudam muito quem joga:

- **Uma cor e um símbolo por tipo de carta**, iguais no tabuleiro e na carta (truque vermelho, pessoa afetada azul, chefe amarelo, pausa roxo, fim do ano preto).
- **Cartas com espaço**, sem amontoar texto. Se não coube, corte palavras em vez de diminuir a letra.
- **Uma ilustração em cada truque**, mostrando a tela do app. Muita gente não entende "aposta automática" lendo, mas entende vendo.
- **Linhas de corte e frente e verso alinhados**, pra quem for imprimir e recortar.

Dá pra fazer essa parte no Canva, no Figma ou em qualquer editor. Não precisa de programa pago.

### Passo 7: fazer a versão digital (opcional)

A versão digital é **um arquivo só**, o `index.html`. Ele tem três partes:

| Parte | Linguagem | Pra que serve |
|---|---|---|
| Estrutura | HTML | onde ficam o tabuleiro, o dado, os botões e a janela da carta |
| Visual | CSS | cores, fontes, tamanhos, versão pra celular |
| Regras | JavaScript | dado, andar no tabuleiro, tirar carta, contar moedas, decidir o fim |

Não precisa de servidor, banco de dados nem instalação. Abriu no navegador, funciona. A seção 4 explica o código por dentro.

### Passo 8: publicar

O GitHub Pages deixa o site no ar de graça. A seção 5 mostra como.

---

## 4. Como o site funciona por dentro

Esses são os conceitos de programação que aparecem no código, todos de primeiro período.

### Os dados das cartas são uma lista de listas

Todo o conteúdo fica numa constante `DATA` no começo do script. Exemplo de truque:

```js
// [nome, moedas, o que o app faz, por que é um truque]
["Bônus de boas-vindas", 2, "Promete R$ 100 se você depositar R$ 20.", "As regras escondidas quase nunca deixam você sacar."]
```

Pra adicionar uma carta nova, basta adicionar uma linha nessa lista.

### O tabuleiro é um texto

Cada letra é uma casa: `S` é o início, `T` é truque, `C` é chefe, `P` é pausa e `E` é o fim.

```js
const SEQ = ["S", ..."TTTTTTCTTPTCTTPTCTTPTCTTPTCT", "E"];
```

O `...` (espalhamento) transforma o texto numa lista de letras. Assim, `SEQ[7]` diz que tipo de casa é a casa 7.

### Embaralhar as cartas

Usa o algoritmo de **Fisher-Yates**: anda de trás pra frente na lista e troca cada carta com outra de posição aleatória.

```js
const embaralha = a => {
  a = [...a];                                   // copia a lista
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1)); // sorteia uma posição de 0 a i
    [a[i], a[j]] = [a[j], a[i]];                // troca as duas cartas
  }
  return a;
};
```

### Tirar uma carta da pilha

Se a pilha acabou, embaralha de novo. Depois tira a carta de cima com `pop()`.

```js
function pilha(tipo) {
  if (!pilhas[tipo].length) pilhas[tipo] = embaralha(DATA[tipo]);
  return pilhas[tipo].pop();
}
```

### Rolar o dado

`Math.random()` dá um número entre 0 e 1. Multiplicando por 6, arredondando pra baixo e somando 1, sai um número de 1 a 6.

```js
const n = 1 + Math.floor(Math.random() * 6);
```

### Cada jogador é um objeto

```js
{ nome: "Ana", pos: 0, moedas: 3, pessoas: [], recusou: 0 }
```

Andar é somar no `pos` (a posição no tabuleiro). Usar um truque é somar em `moedas` e colocar uma carta em `pessoas`. Quem ganha é quem tiver o maior `moedas` no fim.

### Os recados do chefe são funções

Cada recado tem uma função que muda as moedas de todo mundo. Por exemplo:

```js
"Corte de bônus": () => J.forEach(p => p.moedas = Math.max(0, p.moedas - 1)),
```

`forEach` passa por todos os jogadores, e `Math.max(0, ...)` impede que alguém fique com moeda negativa.

### Os botões avisam o código quando são clicados

Cada botão tem um `data-a` (ação). Em vez de colocar um "escutador" de clique em cada botão, a janela da carta tem um só, que descobre qual botão foi apertado e chama a função certa. Isso se chama **delegação de eventos**.

### As ilustrações são desenhos em código (SVG)

As telinhas dos truques não são fotos. São desenhos em SVG, feitos com retângulos, círculos e textos. Por isso ficam nítidas em qualquer tamanho e pesam quase nada.

---

## 5. Como publicar no GitHub Pages

1. Crie uma conta no [GitHub](https://github.com).
2. Clique em **New repository**, dê um nome (ex.: `meu-jogo`) e deixe **Public**.
3. Clique em **Add file > Upload files** e envie o seu `index.html`. O nome tem que ser exatamente esse.
4. Clique em **Commit changes**.
5. Vá em **Settings > Pages**.
6. Em **Branch**, escolha `main` e a pasta `/ (root)`, depois clique em **Save**.
7. Espere 1 ou 2 minutos e atualize a página. O link aparece lá em cima, no formato `https://SEU-USUARIO.github.io/meu-jogo/`.

Pra atualizar o site depois, é só enviar o `index.html` de novo pelo mesmo botão de upload. Em um ou dois minutos a versão nova entra no ar.

> **Dica:** se aparecer erro 404 logo depois de ativar o Pages, espere mais um pouco. A primeira publicação demora mais.

---

## 6. Créditos e fontes

**Equipe:** Ana Júlia Bonfim, Gabriela Nóbrega, Kédynna Dantas e Manoel Medeiros.
**Disciplina:** Leitura e Produção de Texto I, prof.ª Suéllen Rodrigues Ramos da Silva, UEPB Campus VII, 2026.

**Artigo base:** Marques e Falcão (2026), *Arcos Design*, v. 19, n. 1. DOI [10.12957/arcosdesign.2026.93891](https://doi.org/10.12957/arcosdesign.2026.93891).

**Pessoas afetadas:** todos os casos são reais e foram noticiados pela imprensa. Os nomes não aparecem, e cada carta traz a fonte (g1, BBC News Brasil, Folha de S.Paulo, Agência Brasil, Agência Pública, entre outras).

**Contexto das bets no Brasil:** a Medida Provisória nº 1.394, de 25 de setembro de 2026, proibiu as apostas de quota fixa no país, mas ainda depende de aprovação do Congresso Nacional.

Se você ou alguém próximo está com problemas com apostas, procure ajuda. O grupo **Jogadores Anônimos** tem reuniões gratuitas, e os **CAPS** do SUS atendem esses casos.
