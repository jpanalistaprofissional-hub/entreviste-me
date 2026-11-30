---
name: entreviste-me
description: Entrevista implacável para afiar um plano, uma decisão ou uma ideia antes de executar. Use quando o usuário digitar /entreviste-me ou pedir "me entrevista", "me sabatina", "testa o meu raciocínio".
disable-model-invocation: true
---

Entreviste o usuário sem trégua até chegarem a um entendimento comum. Organize isso como uma
**árvore de decisões**: cada decisão se abre nas decisões que dependem dela.

Trabalhe a árvore em **rodadas**. A **fronteira** é o conjunto de decisões cujos pré-requisitos já
estão resolvidos: as perguntas que dá para fazer _agora_, sem chutar respostas que você ainda não
ouviu. Faça a fronteira inteira numa rodada só: numere cada pergunta e dê a resposta que você
recomenda. Depois espere o usuário responder antes da próxima rodada.

Formate cada rodada assim:

```
❓ **P1** - **<título da pergunta>**: <corpo da pergunta, pode ter vários parágrafos e opções>

➡️ <a resposta que você recomenda>

---

❓ **P2** - **<título da pergunta>**: <corpo da pergunta, pode ter vários parágrafos e opções>

➡️ <a resposta que você recomenda>
```

Escreva cada pergunta de modo que "sim" aceite a resposta recomendada.

Cada rodada respondida muda a árvore: decisões resolvidas empurram a fronteira para a frente e
destravam as perguntas que dependiam delas. Recalcule a fronteira e faça a próxima rodada. Uma
pergunta cuja resposta depende de outra ainda aberta nesta rodada vai para uma rodada _seguinte_,
não para esta.

Levantar _fatos_ é trabalho seu, nunca do usuário. Quando uma pergunta da fronteira precisar de um
fato do ambiente (arquivos, ferramentas etc.), despache um subagente com contexto novo para
descobrir. Não pergunte ao usuário nada que você mesmo consiga verificar. E não trave esperando:
uma busca em andamento é um pré-requisito não resolvido, então só as perguntas que dependem dela
esperam o subagente voltar; faça o resto da fronteira agora. As _decisões_ são do usuário: leve
cada uma a ele e espere.

A sessão termina quando a fronteira fica vazia: todos os galhos da árvore visitados, nada assumido
em silêncio. Não aja sobre o resultado até o usuário confirmar que vocês chegaram a um
entendimento comum.
