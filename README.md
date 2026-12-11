# Site Bevilaqua Veículos

Site em HTML puro, sem framework e sem servidor. Roda direto no GitHub Pages.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `bevilaqua-site`), público.
2. Clique em **Add file > Upload files** e arraste TUDO que está nesta pasta (o `index.html`, a pasta `img` e o arquivo `.nojekyll`). Depois clique em **Commit changes**.
3. Vá em **Settings > Pages**. Em "Build and deployment", escolha **Deploy from a branch**, branch **main** e pasta **/ (root)**. Salve.
4. Em 1 ou 2 minutos o site aparece em `https://SEU-USUARIO.github.io/bevilaqua-site/`.

## O que você precisa preencher (abra o `index.html` e procure pelos nomes)

| O que | Onde procurar | Exemplo |
|---|---|---|
| WhatsApp da loja | `WA_NUMBER` | já está com o número do site antigo (5514996200203). Troque se for outro |
| Link do Mercado Livre da aba "Faça sua análise" | `ML_URL` | link da loja ou do anúncio |
| Depoimentos dos clientes | `DEPOIMENTOS` | nome, carro, texto e foto opcional |
| Endereço e horário | seção `id="contato"` | já vieram do site antigo. Confira |

## Leads (Supabase)

Os formulários do site já estão ligados ao projeto "Beviláqua" no Supabase. Cada envio vira uma linha em uma tabela:

- `leads_bevilaqua`: do quiz antigo (não é mais usada pelo site).
- `avaliacoes_bevilaqua`: aba "Venda seu carro" (objetivo, carro, ano, km, observações).
- `consorcio_bevilaqua`: formulário interativo de consórcio de veículos (tipo de veículo, crédito, parcela, prazo).

- Para ver os leads: Supabase > Table Editor > `leads_bevilaqua`. Dá para exportar em CSV e abrir no Google Sheets.
- A chave que está no `index.html` (`SUPABASE_KEY`) é a chave pública. Ela só consegue INSERIR linhas nessa tabela. Ninguém de fora consegue ler nem apagar os leads.
- Para testar: publique o site, faça o quiz e confira se a linha apareceu na tabela. Pelo preview do Claude o envio não funciona, só no site publicado.

## Vista 360° dos carros

O giro liga sozinho quando existirem 36 fotos do carro em uma pasta com o nome do carro:

```
img/polo/01.jpg ... img/polo/36.jpg
img/prisma/01.jpg ... img/prisma/36.jpg
img/gol/01.jpg ... img/gol/36.jpg
```

Grave um vídeo de uns 30 a 40 segundos dando a volta no carro, sempre na mesma distância e altura, e gere as fotos com o ffmpeg (troque 40 pela duração do vídeo em segundos):

```
mkdir -p img/polo
ffmpeg -i polo.mp4 -vf "fps=36/40,scale=1400:-2" -frames:v 36 -q:v 3 img/polo/%02d.jpg
```

Se o carro girar para o lado contrário ao do dedo, coloque `data-dir="-1"` na `div` com `class="spin"` daquele carro.

## Para adicionar um carro novo

Copie um bloco `<article class="item" ...>` inteiro em `index.html`, troque o id, os textos, as fotos e o id do `dialog` (`d-nome`), e use o mesmo nome no botão `data-open="d-nome"` e na pasta do 360.

## Carros com "Fotos em breve"

Os carros marcados com `class="item soon"` ainda não têm fotos. Quando chegarem, troque a `div class="cphoto ph"` por `<img class="cphoto" src="img/nome.jpg" alt="...">` e, se quiser o botão "Ver detalhes", copie o `dialog` de um dos três carros completos (Polo, Prisma ou Gol).

## Rastreamento de anúncios (opcional)

No `index.html`, procure `META_PIXEL_ID` e `GTM_ID`. Preencha **um** dos dois (se usar o GTM para disparar o Pixel, deixe o `META_PIXEL_ID` vazio, senão conta em dobro).

Eventos que o site envia: `Lead` (consórcio e venda seu carro), `Contact` (qualquer toque em botão de WhatsApp), `ViewContent` (abrir "Ver detalhes") e `tab_view` (troca de aba).


## Tema claro e escuro
O botão de sol/lua no menu troca entre o tema escuro (padrão) e o claro. A escolha fica salva no aparelho de cada pessoa.
As cores ficam nas variáveis do começo do CSS (`:root` e `html[data-theme="light"]`).

## Fontes
Russo One (títulos, parecida com a fonte do logo), Playfair Display e Inter (textos), na pasta `fonts/`, já dentro do site. Não depende de internet nem do Google Fonts. Licenças na mesma pasta.
