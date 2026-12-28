# Planner das lives

Calendário mensal de lives, promoções e cupons. Abre por link, sem login e sem instalação.

```
index.html                  a página
data/agenda.json            lives, promoções e cupons
data/apresentadores.json    nomes e cores
README.md                   este guia
```

## Leia antes de usar

- **O que você edita só aparece para a equipe depois de clicar em Publicar.** Até lá, fica salvo apenas no seu navegador.
- **Qualquer pessoa com o link vê tudo, inclusive os cupons.** Não coloque dados de clientes nem cupons que ainda são segredo.
- No plano gratuito do GitHub, o repositório precisa ser público. Versões antigas da agenda também ficam visíveis no histórico.

## Publicar no GitHub Pages

1. Entre em [github.com](https://github.com) e crie um repositório em **New repository**. Dê um nome, como `planner-lives`, e escolha **Public**.
2. No repositório, escolha **uploading an existing file** (ou **Add file > Upload files**).
3. Arraste `index.html`, `README.md` e a pasta `data` inteira. Clique em **Commit changes**.
4. Abra **Settings > Pages**.
5. Em **Build and deployment**, no campo **Source**, escolha **Deploy from a branch**.
6. Em **Branch**, escolha `main` e a pasta `/ (root)`. Clique em **Save**.
7. Espere alguns minutos e recarregue essa tela. O link aparece no topo, neste formato:

   `https://SEU-USUARIO.github.io/planner-lives/`

Esse é o link para mandar aos apresentadores.

Guia oficial: [Configurar a publicação no GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Atualizar a agenda

1. Abra o link e clique em um dia para adicionar, editar ou excluir ações.
2. Clique em **Publicar**.
3. Em poucos minutos, a equipe vê as novidades ao recarregar o mesmo link.

### Ativar o botão Publicar (uma vez por navegador)

O botão grava a agenda no GitHub com uma chave sua. Os apresentadores não precisam dela.

1. Na página, clique em **Publicar** e em **Crie a chave no GitHub**.
2. Em **Repository access**, marque **Only select repositories** e escolha `planner-lives`.
3. Confira se a permissão **Contents** está como **Read and write**.
4. Clique em **Generate token**, copie a chave, cole na página e clique em **Salvar chave**.

Cuidados com a chave:

- Ela fica guardada só naquele navegador. Não use em computador compartilhado, não mande para ninguém e nunca coloque nos arquivos do repositório.
- Ela vale até 366 dias. Quando vencer, a página pede outra.
- Para cancelar, apague em **Settings > Developer settings > Personal access tokens > Fine-grained tokens**.

### Outras formas

- **Direto no arquivo:** no GitHub, abra `data/agenda.json`, clique no lápis, edite e clique em **Commit changes**. Se houver um erro no arquivo, a página avisa qual é o item.
- **Importar:** troca a agenda da sua tela pela de um arquivo JSON. Depois, clique em **Publicar**.
- **Exportar:** baixa uma cópia de segurança. Para publicar sem a chave, envie os arquivos exportados para a pasta `data` do repositório, em **Add file > Upload files**, com os nomes `agenda.json` e `apresentadores.json`.

### Quando mais de uma pessoa publica

As edições de duas pessoas não se juntam. Se alguém publicar antes de você, a página avisa e deixa você escolher qual versão vale.

## Formato dos dados

`data/agenda.json` é uma lista. Datas em `aaaa-mm-dd` e horários em `hh:mm`.

```json
[
  {"id": "live-1", "tipo": "live", "titulo": "Live de ofertas", "data": "2027-01-07", "horaInicio": "20:00", "horaFim": "21:00", "apresentador": "Graziele", "canal": "Shopee", "cupom": "Cupom 25%", "descricao": "Mostrar os lançamentos"},
  {"id": "promo-1", "tipo": "promocao", "titulo": "Frete grátis", "data": "2027-01-08", "dataFim": "2027-01-10", "descricao": "Só na loja virtual"},
  {"id": "cupom-1", "tipo": "cupom", "titulo": "Cupom da semana", "data": "2027-01-11", "validade": "2027-01-17", "codigo": "EXEMPLO15", "descricao": "15% nas lives"}
]
```

- `descricao` e `canal` são opcionais em todos os tipos.
- `cupom` é um texto livre opcional em lives e promoções, como "Moedinhas e Cupom 25%". Ele aparece na ação, mas não entra no painel nem no total de cupons; para isso, cadastre uma ação do tipo cupom.
- `id` não pode se repetir.
- `apresentador` é opcional e deve ser igual ao nome em `apresentadores.json`.
- Em lives e promoções, `dataFim` é o último dia. Sem ele, o item vale só no dia de `data`.
- No cupom, `data` é o primeiro dia e `validade` é o último.
- A agenda começa vazia, só com `[]`.

`data/apresentadores.json`:

```json
[
  {"nome": "Thayná", "cor": "#F8BBD0"}
]
```

## Como a página conta

- Os botões coloridos ao lado do mês são legenda, filtro e resumo: horas de cada apresentador e total de lives, promoções e cupons. Os números são do mês inteiro e não mudam com os filtros.
- No computador, o mês inteiro cabe na tela e as semanas têm a mesma altura. Quando não cabe tudo em um dia, aparece "+2", por exemplo. Clique no dia para ver tudo.
- Uma ação com data inicial e final aparece em todos os dias do período.
- Live de vários dias conta uma live por dia, com as horas de cada dia.
- Promoção ou cupom de vários dias conta uma vez por mês, mesmo que tenha começado antes.
- O filtro por apresentador vale para as lives. Promoções e cupons continuam aparecendo, porque são de todos.
- Live que termina depois da meia-noite conta as horas no dia em que começou.

## Ajustes

- **Outro repositório:** se mudar o nome ou a conta, atualize `REPOSITORIO` no `index.html`.
- **Mês de abertura:** a página abre em janeiro de 2027 até ele chegar e, depois, no mês atual. Para mudar, edite `PRIMEIRO_MES` no `index.html`.
- **Semana começando na segunda:** no `index.html`, troque `INICIO_SEMANA = 0` por `INICIO_SEMANA = 1`.
- **Abrir direto do computador:** com dois cliques no `index.html`, a página abre com a agenda vazia, porque o navegador não lê a pasta `data` nesse caso. Use **Importar** para ver a sua agenda.
