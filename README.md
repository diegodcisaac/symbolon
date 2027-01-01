<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Sýmbolon e a frase: A IA compara o posicionamento com o que a marca publica e identifica os desvios. À direita, a ursa Chocolat, sentada, segura as duas metades de um disco de argila quebrado, com uma fita vermelha no chão">
</picture>

# Sýmbolon: o que a marca diz e o que ela publica

**Compare o posicionamento da marca com o que ela publica, identifique os desvios e decida o tratamento de cada um.**

[English version](README.en.md)

O guia define uma marca. Com o tempo, o site, as publicações e as respostas a clientes passam a apresentar outra, sem que ninguém tenha decidido essa mudança.

O Sýmbolon é uma skill, um pacote de instruções para agentes de IA, que compara os dois conjuntos. A IA mostra apenas as diferenças, com o trecho de cada lado, e ajuda você a escolher entre corrigir a peça, atualizar o posicionamento ou aceitar a diferença e registrar o motivo.

O método atende empresas que cuidam da própria marca e profissionais que trabalham com marcas de clientes. Um guia formal é dispensável: uma frase sobre a marca basta para começar.

## Exemplo

A dona de uma academia diz que ela é "para quem nunca se deu bem em academia". O caso é fictício.

> **Combinado:** "Ninguém fica sozinho no primeiro dia."
>
> **Uma cliente, no WhatsApp:** "Nunca treinei e tenho vergonha. Como é o primeiro dia?"
>
> **A resposta que saiu:** "Os planos começam em R$ 99. Quer que eu mande o link da matrícula?"

Essa diferença encabeça a lista porque ocorreu com o público prioritário da academia. O [caso completo](skills/symbolon/exemplos/academia-sem-guia.md) traz as decisões da dona. Um [segundo caso, com guia](skills/symbolon/exemplos/moveis-com-guia.md), inclui uma diferença intencional.

## Entregas

<img src="assets/chocolat-cena.jpg" alt="Chocolat, sentada, segura um disco de argila com as duas metades juntas, amarradas por uma fita vermelha. À esquerda, cinco discos coloridos partidos no chão">

1. As diferenças em ordem de importância, com o trecho dos dois lados.
2. A classificação de cada uma: ausência, contradição, excesso ou desencontro entre duas peças.
3. A situação de cada uma: escolha deliberada, decisão ainda não publicada ou motivo sem registro.
4. Uma proposta de tratamento para cada diferença e uma nova versão da peça mais urgente.
5. A lista das decisões que você tomar, para arquivar com o guia.

## Como usar

Informe como a marca se define, cole as peças e adapte um destes pedidos:

- "A minha marca quer ser [frase]. Estes são os últimos posts. Combina?"
- "Este é o nosso guia, e este é o site. Onde eles não batem?"
- "Estas são as respostas que demos a clientes. Parecem a nossa marca?"
- "Faz dois anos que não mexemos no posicionamento. Ele ainda vale?"

De oito a doze peças, de canais diferentes, já formam uma boa amostra. Antes de enviar o material, remova nomes, telefones e informações confidenciais.

## Três leituras

A partir da versão 0.2.0, a skill também compara o que a marca diz com o que ela comprova e com o que as pessoas contam nas redes. São oito critérios: utilidade, diferença, jeito de falar, palavra cumprida, trato com as pessoas, propósito, sustentabilidade e inclusão. Cole os comentários ou use um agente com acesso à busca e peça:

- "O que falam da minha marca bate com o que ela diz?"
- "O nosso discurso de sustentabilidade se sustenta?"

A resposta mostra as tensões que têm prova dos dois lados e o que falta para confirmar cada uma.

## Diagnóstico da própria empresa

A partir da versão 0.4.0, a skill também faz um diagnóstico para quem quer examinar a própria empresa. Ela pede os dados internos que você puder mostrar, procura o que é público e entrega um parecer com conclusão, fontes, grau de certeza, resposta da empresa e o que não deu para verificar. Peça:

- "Faz um diagnóstico da nossa marca. O que prometemos se sustenta?"
- "Estes são os nossos dados de entrega e de devolução. Combinam com o site?"

O parecer separa o que veio de dentro do que qualquer pessoa pode conferir, e não suaviza o resultado. Envie só totais e tabelas, sem dados pessoais de clientes ou de funcionários.

O método foi testado em 20 marcas, só com informação pública. Três avaliadores de IA classificaram separadamente as provas de 18 delas e deram a mesma resposta em 105 de 144 casos. Por isso, trate a classificação como ponto de partida e leia as provas. O uso com dados internos ainda não foi testado.

## Limites

- **Uma diferença nem sempre é um erro.** O guia também pode estar desatualizado.
- **A marca não recebe nota.** Uma amostra de poucas peças não sustenta uma porcentagem.
- **A análise se restringe ao que foi publicado e ao que você enviar.** O cumprimento da promessa na loja ou no atendimento presencial fica fora do alcance. Comentários nas redes contam experiências e não medem a opinião de todos.
- **As decisões são suas.** A skill não altera nada por conta própria.

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code** e em **Download ZIP**. Descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `symbolon`, que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin** e envie o arquivo compactado. Se o menu exibir **Customize**, acesse Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Inicie uma conversa, informe como a marca se define e cole as peças.

A execução de código precisa estar ativada nas configurações. Se o menu for diferente, consulte a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/symbolon
/plugin install symbolon@symbolon
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/symbolon -g
```

Requer [Node.js](https://nodejs.org) 22.20 ou superior. A opção `-g` instala a skill para todos os projetos.

## Skills relacionadas

| Objetivo | Skill |
|---|---|
| Comparar um conjunto de peças com o posicionamento da marca | Sýmbolon |
| Eliminar marcas de texto gerado por IA | [unslop-your-brand](https://github.com/diegodcisaac/unslop-your-brand) |
| Avaliar uma ideia ou uma peça | [strategy-evaluating-creative](https://github.com/diegodcisaac/strategy-scrapbook-skills/blob/main/skills/strategy-evaluating-creative/SKILL.md) |
| Definir o que a marca deve mostrar | [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) |
| Definir os territórios da marca | [Ethos](https://github.com/diegodcisaac/Ethos) |

## Origem do nome

Na Grécia antiga, duas pessoas partiam um osso ou uma moeda, e cada uma guardava a sua metade. No reencontro, a união das metades comprovava o acordo. Aqui, uma metade é o que a marca definiu ser, e a outra é o que ela publica. A aplicação a marcas é interpretação nossa.

## Créditos

O método vem da [egm-drift-report](https://github.com/google/elephant-goldfish-model/blob/b60338cdfbccfd2783ada25473513f3b2a20ac5f/skills/egm-drift-report/SKILL.md), do Google, que verifica se um programa ainda corresponde aos documentos que o descrevem. O arquivo [CREDITOS.md](CREDITOS.md) registra o que foi mantido e o que mudou.

Para apontar um erro, [abra uma issue](https://github.com/diegodcisaac/symbolon/issues). As mudanças estão no [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

[Diego Isaac](https://diegoisaac.com.br) é estrategista de marcas e desenvolve skills de IA para estratégia, marca e comunicação. A Chocolat, sua assistente pessoal de IA, colaborou no projeto. O conto [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html) imagina como essa parceria começou.

## Licença

[MIT](LICENSE). A parte adaptada do Google segue a [Apache 2.0](skills/symbolon/licencas/apache-2.0.txt).
