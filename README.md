# entreviste-me

Skill para o **Claude Code** que transforma uma ideia solta em decisões claras. Ela te entrevista
em rodadas e, em cada pergunta, já traz a resposta que recomenda. Só termina quando não sobra
nenhuma decisão assumida em silêncio.

É a tradução para o português da skill `grill-me` (com a `grilling`, que roda por baixo) do
[Matt Pocock](https://github.com/mattpocock/skills), publicada sob licença MIT. As duas viraram uma
skill só, para instalar copiando uma única pasta.

## Como funciona

- Monta uma **árvore de decisões**: cada decisão se abre nas que dependem dela.
- Pergunta em **rodadas**. Cada rodada traz todas as perguntas que já dá para responder, numeradas
  e com uma recomendação. Responder "sim" aceita a recomendação.
- Nunca pergunta algo que depende de uma resposta que você ainda não deu.
- Se precisa de um fato (um arquivo, uma configuração), vai buscar sozinha em vez de perguntar.
- Não grava arquivo nenhum. O resultado é a ideia mais clara na sua cabeça e na conversa.

## Instalação

Copie a pasta `entreviste-me/` para a pasta de skills do Claude Code:

- Para todos os projetos: `~/.claude/skills/entreviste-me/`
  (no Windows: `%USERPROFILE%\.claude\skills\entreviste-me\`)
- Só para um projeto: `.claude/skills/entreviste-me/`, dentro do projeto

```bash
git clone https://github.com/jpanalistaprofissional-hub/entreviste-me.git
mkdir -p ~/.claude/skills
cp -r entreviste-me/entreviste-me ~/.claude/skills/
```

Abra uma conversa nova do Claude Code e digite `/entreviste-me` para conferir.

## Exemplo de uso

Comece numa **conversa nova** e com o **modo de planejamento desligado**, porque ele faz o agente
correr para entregar um plano em vez de perguntar:

```
/entreviste-me Quero lançar um curso de tráfego pago para donos de restaurante.
```

A primeira rodada vem mais ou menos assim:

```
❓ P1 - Público: é para o dono que faz os próprios anúncios ou para quem vai contratar alguém?

➡️ O dono que faz os próprios anúncios.

---

❓ P2 - Formato: aulas gravadas ou turma ao vivo?

➡️ Gravado, com um encontro ao vivo por mês.
```

Responda "sim", corrija ou diga "não sei". As próximas rodadas partem do que você decidiu.

## Dicas para render

- **Você manda no escopo.** Discorde, corte pergunta que desvia do assunto e diga "não sei" quando
  for verdade. Uma sessão em que você só disse "concordo" não decidiu nada.
- **Conte rodadas, não perguntas.** Quatro rodadas com 40 perguntas é uma sessão normal. Se passar
  de 200, a ideia estava grande demais: peça para dividir em partes e entreviste uma de cada vez.
- **Tem pergunta que só se responde vendo.** "Como essa tela deve parecer?" pede um rascunho, não
  mais conversa. Faça o rascunho e volte com a resposta.
- **Use o seu melhor modelo.** A qualidade das perguntas depende do que o modelo sabe.
- Prefere uma pergunta por vez? Acrescente ao seu `CLAUDE.md`: `Ao entrevistar, faça uma pergunta
  por vez.`

## Créditos e licença

Método original: [`grill-me` e `grilling`](https://github.com/mattpocock/skills), de Matt Pocock
(MIT). Tradução e adaptação para o português sob a mesma licença. Veja [LICENSE](LICENSE).
