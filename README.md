# 🎲 Roleta & Chaves

**Sorteios e torneios direto no navegador — sem cadastro, sem instalar nada.**

👉 **Acesse:** https://itsbryfrost.github.io/roleta-e-chaves/

---

## Para que serve

Um site simples com duas ferramentas para grupos, streams, aulas, campeonatos entre amigos, eventos e qualquer situação em que você precise escolher alguém de forma justa ou organizar um mata-mata:

| Ferramenta | O que faz |
|---|---|
| **🎯 Roleta** | Sorteia **1 ou mais pessoas de uma vez**, sem repetir ninguém no mesmo sorteio. |
| **🏆 Chaves / Bracket** | Monta um **torneio eliminatório** (mata-mata) com 4, 8, 16, 32, 64 ou 128 participantes, e você vai marcando quem venceu até chegar ao campeão. |

Tudo roda no seu navegador. **Nenhum dado é enviado para servidor nenhum** — os nomes ficam salvos só no seu próprio navegador.

---

## 🎯 Roleta — como usar

1. Abra a aba **Roleta** (é a que abre por padrão).
2. Na caixa **Participantes**, escreva **um nome por linha**.
3. Em **"Quantos sortear de uma vez?"**, coloque quantas pessoas você quer sortear (ex.: `1`, `3`, `5`).
4. Clique em **Girar 🎯**.
5. A roleta gira uma vez para cada pessoa sorteada. Quem já saiu é retirado da roda durante aquele sorteio, então **ninguém sai repetido**.
6. Os sorteados aparecem em ordem (**1º, 2º, 3º…**) embaixo da roleta, e cada sorteio fica registrado no **histórico** (com horário).

### Opções da roleta

| Opção | O que faz |
|---|---|
| **Remover sorteados da lista depois** | Ao terminar, tira da lista quem foi sorteado. Útil para várias rodadas seguidas sem repetir (ex.: ordem de apresentação). |
| **Modo rápido (sem animação)** | Sorteia instantaneamente, sem a roleta girando. |
| **Embaralhar** | Mistura a ordem dos nomes na lista (e na roda). |
| **Usar nas chaves →** | Copia a lista de nomes para a aba **Chaves**, para montar um torneio com as mesmas pessoas. |

---

## 🏆 Chaves / Bracket — como usar

1. Abra a aba **Chaves / Bracket**.
2. Escreva **um nome por linha** (pessoas, times, duplas, o que quiser).
3. A quantidade de nomes precisa ser **exatamente 4, 8, 16, 32, 64 ou 128**.
   - Se não fechar, aparece um aviso dizendo quantos faltam ou sobram — por exemplo: *"Faltam 5 para fechar uma chave de 16 (ou remova 3 para 8)"*.
   - Enquanto o número não estiver certo, o botão de gerar fica bloqueado. **Não existe "BYE"** (ninguém passa de fase sem jogar).
4. Deixe **Embaralhar posições** marcado para sortear os confrontos, ou desmarque para usar a ordem da lista (1º contra 2º, 3º contra 4º, …).
5. Clique em **Gerar chaves 🏆**.
6. Em cada confronto, **clique no nome de quem venceu**:
   - O vencedor fica **verde** e avança para a próxima fase.
   - Quem perdeu continua visível, mas **riscado**.
7. Errou? **Clique no outro nome** do mesmo confronto. As fases seguintes se ajustam sozinhas.
8. Quando a final for decidida, o **campeão 🏆** aparece no centro.

### Como a chave é organizada

- A chave é **dos dois lados**: metade dos participantes à esquerda, metade à direita, e os dois lados se encontram na **Final, no meio**.
- As fases recebem nomes automaticamente: **Rodada 1 → Oitavas → Quartas → Semifinal → Final**.
- Linhas ligam cada par de confrontos ao jogo seguinte.
- Chaves grandes (32+) podem ser roladas para os lados dentro da área da chave.
- **Limpar resultados** apaga os vencedores mas mantém os mesmos confrontos. **Gerar chaves** de novo cria confrontos novos (pede confirmação se já houver resultados).

---

## 💾 Seus dados

- Os nomes da roleta, os nomes das chaves e a chave em andamento ficam salvos **no seu navegador** (`localStorage`). Se você fechar e abrir de novo, continua de onde parou.
- Nada vai para a internet. Em outro computador ou outro navegador, a lista começa vazia.
- Para começar do zero, basta apagar os nomes da caixa (ou limpar os dados do site no navegador).

---

## 🛠️ Detalhes técnicos

- **Um único arquivo** (`index.html`) com HTML, CSS e JavaScript puro — sem frameworks, sem build, sem dependências (só a fonte *Space Grotesk* do Google Fonts).
- Hospedado de graça no **GitHub Pages** a partir da branch `main`.
- Funciona no celular e no computador.

### Rodar localmente

Baixe o repositório e abra o `index.html` no navegador. Ou, se preferir um servidor local:

```bash
git clone https://github.com/ItsBryFrost/roleta-e-chaves.git
cd roleta-e-chaves
python -m http.server 8000
# abra http://localhost:8000
```

### Publicar alterações

Qualquer commit enviado para a branch `main` é publicado automaticamente pelo GitHub Pages em cerca de 1 minuto.

---

## English (short)

**Roleta & Chaves** is a free, client-side web app with two tools: a **spinning wheel picker** that can draw one or several people at once without repeats, and a **single-elimination tournament bracket** for exactly 4/8/16/32/64/128 entrants (no byes), laid out on two sides meeting at the final. Click a name to advance the winner; click the other name to correct. Everything is stored locally in your browser. Live at https://itsbryfrost.github.io/roleta-e-chaves/
