<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Sýmbolon e a frase: A IA compara o que a marca diz ser com o que ela publica e mostra as diferenças. À direita, a ursa Chocolat, sentada, segura as duas metades de um disco de argila quebrado, com uma fita vermelha no chão">
</picture>

# Sýmbolon: o que a marca diz e o que ela publica

**Compare o que a sua marca diz ser com o que ela publica, veja onde os dois não combinam e decida o que fazer.**

[English version](README.en.md)

O guia diz uma coisa. O site, os posts e as respostas a clientes vão dizendo outra, e ninguém decidiu isso. Você cola os dois na conversa. A IA mostra só as diferenças, com o trecho de cada lado, e ajuda a escolher entre mudar a peça, atualizar o combinado ou aceitar e anotar o motivo.

Serve para quem cuida do próprio negócio e para quem trabalha com marcas de outras pessoas. Não precisa ter guia: uma frase sobre a marca já basta para começar.

Uma skill é um conjunto de instruções que ensina a IA a fazer um trabalho.

## Por que Sýmbolon

Na Grécia antiga, duas pessoas partiam um osso ou uma moeda, e cada uma guardava a sua metade. Quando se encontravam de novo, juntar as metades provava o acordo. Aqui, uma metade é o que a marca combinou ser. A outra é o que está no ar. A ligação com marca é interpretação nossa.

## Experimente

Copie um destes e complete com o seu caso:

- "A minha marca quer ser [frase]. Estes são os últimos posts. Combina?"
- "Este é o nosso guia, e este é o site. Onde eles não batem?"
- "Estas são as respostas que demos a clientes. Parecem a nossa marca?"
- "Faz dois anos que não mexemos no posicionamento. Ele ainda vale?"

De oito a doze peças, de lugares diferentes, já mostram bastante. Antes de enviar, tire nomes, telefones e o que for confidencial.

## Veja funcionando

A dona de uma academia diz que ela é "para quem nunca se deu bem em academia". O caso é inventado.

> **Combinado:** "Ninguém fica sozinho no primeiro dia."
>
> **Uma cliente, no WhatsApp:** "Nunca treinei e tenho vergonha. Como é o primeiro dia?"
>
> **A resposta que saiu:** "Os planos começam em R$ 99. Quer que eu mande o link da matrícula?"

Essa foi a primeira diferença da lista, porque aconteceu com a pessoa para quem a academia existe. Leia [o caso inteiro](skills/symbolon/exemplos/academia-sem-guia.md), com as decisões da dona, ou [um caso com guia](skills/symbolon/exemplos/moveis-com-guia.md), em que uma das diferenças era de propósito.

## O que você recebe

<img src="assets/chocolat-cena.jpg" alt="Chocolat, sentada, segura um disco de argila com as duas metades juntas, amarradas por uma fita vermelha. À esquerda, cinco discos coloridos partidos no chão">

1. As diferenças, da mais importante para a menos, com o trecho dos dois lados.
2. O tipo de cada uma: algo que falta, que contraria, que sobra ou duas peças que se desencontram.
3. Se foi escolha de alguém, se já estava decidido e falta publicar, ou se ninguém registrou o motivo.
4. Uma proposta para cada, e uma versão nova da peça mais urgente.
5. Depois que você decide, a lista de decisões para guardar com o guia.

## O que ela não faz

- **Não trata diferença como erro.** Às vezes é o guia que ficou velho.
- **Não dá nota para a marca.** Algumas peças não sustentam uma porcentagem.
- **Não sabe se a marca cumpre o que promete.** Ela lê o que foi publicado, e não o que acontece na loja.
- **Não muda nada sozinha.** As decisões são suas.

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code**, depois em **Download ZIP**, e descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `symbolon` que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin**, e envie o arquivo. Se o seu menu mostrar **Customize**, vá em Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Abra uma conversa, conte o que a marca diz ser e cole as peças.

A execução de código precisa estar ligada nas configurações. Se o menu estiver diferente, veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/symbolon
/plugin install symbolon@symbolon
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/symbolon -g
```

Precisa do [Node.js](https://nodejs.org) 22.20 ou mais novo. O `-g` instala para todos os seus projetos.

## Quando usar outra

| Você quer | Use |
|---|---|
| Comparar várias peças com o que a marca diz ser | Esta |
| Tirar a cara de IA de um texto | [unslop-your-brand](https://github.com/diegodcisaac/unslop-your-brand#em-português) |
| Avaliar uma ideia ou uma peça | [strategy-evaluating-creative](https://github.com/diegodcisaac/strategy-scrapbook-skills/blob/main/skills/strategy-evaluating-creative/SKILL.md) |
| Decidir o que a marca deve mostrar | [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) |
| Escolher os temas da marca | [Ethos](https://github.com/diegodcisaac/Ethos) |

## Créditos

O método vem da [egm-drift-report](https://github.com/google/elephant-goldfish-model/blob/b60338cdfbccfd2783ada25473513f3b2a20ac5f/skills/egm-drift-report/SKILL.md), do Google, que confere se um programa ainda corresponde aos documentos que o descrevem. O que ficou e o que mudou está em [CREDITOS.md](CREDITOS.md).

Encontrou um erro? [Abra uma issue](https://github.com/diegodcisaac/symbolon/issues). As mudanças estão no [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

Feito por [Diego Isaac](https://diegoisaac.com.br), estrategista de marcas explorando a IA, com a ajuda da Chocolat, a assistente pessoal de IA que aparece nas imagens desta página.

## Licença

[MIT](LICENSE). A parte adaptada do Google segue a [Apache 2.0](skills/symbolon/licencas/apache-2.0.txt).
