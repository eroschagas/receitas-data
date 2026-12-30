# Cadastro de receitas e fotos para o Eros Receitaria

O site consome somente `eroschagas/receitas-data`. O GPT organiza a receita; o JSON guarda o conteúdo e aponta para fotos públicas. Nenhuma receita é carregada de um arquivo local do site.

## Receitas com sabores

Quando a mesma base tiver recheios, coberturas ou molhos diferentes, leia [FLAVOR_GUIDE.md](FLAVOR_GUIDE.md). Mantenha ingredientes e etapas comuns na raiz e use `flavors` para o que muda. O primeiro sabor é o padrão; `flavorStepIndex` define a inserção das etapas específicas. Numere ingredientes globalmente entre base e todos os sabores. O exemplo completo é `recipes/lanches/onigiri.json`.

## Ingredientes com IDs e quantidades nas etapas

Leia [INGREDIENT_GUIDE.md](INGREDIENT_GUIDE.md) antes de escrever a receita. Cada ingrediente deve ter `id` inteiro obrigatório, sequencial a partir de 1, único dentro da própria receita. Toda quantidade de ingrediente citada em `steps[].text` ou `steps[].title` deve usar `{{quantity:ID}}`, sem duplicar a unidade. A referência precisa existir e ter `quantity` numérica; ingredientes `quantity: null` continuam como “a gosto” ou “até cobrir”. Tempos, temperaturas e medidas operacionais continuam literais. Valide os IDs e as referências com o Zod do site antes de publicar.

## Prioridades editoriais

1. **Essencial para o Recipe do Google:** nome do prato e fotografia do prato pronto, pública, rastreável e correspondente ao conteúdo. O site também exige ingredientes, etapas, descrição, tempos e rendimento para oferecer uma receita utilizável.
2. **Primeira melhoria recomendada:** três recortes reais da mesma foto, em 1:1, 4:3 e 16:9, com dimensões verdadeiras. O mínimo indicado pelo Google para essas imagens é 50.000 pixels (largura × altura). Nosso alvo editorial é 1200×1200, 1200×900 e 1600×900. Esses tamanhos são escolhas do projeto; não são três dimensões obrigatórias do Google.
3. **Enriquecimento recomendado:** autoria verdadeira, data real de publicação e culinária, quando conhecidas. Informe descanso, refrigeração ou espera em `restMinutes` para compor o tempo total.
4. **Somente com dados verificáveis e suporte de interface:** avaliações, calorias e vídeo. O projeto não fabrica nem publica esses campos automaticamente. Uma nota pessoal não é uma avaliação agregada de leitores.

Referências: [Recipe — Google Search Central](https://developers.google.com/search/docs/appearance/structured-data/recipe), [boas práticas de imagens](https://developers.google.com/search/docs/appearance/google-images) e [regras gerais de dados estruturados](https://developers.google.com/search/docs/appearance/structured-data/sd-policies).

## Ao enviar uma foto ao GPT

Envie preferencialmente a fotografia original, nítida, sem textos sobre o prato e com margem ao redor da comida. Uma foto muito fechada pode perder partes do prato nos recortes; nesse caso, escolha outro enquadramento ou envie outro original. Não invente partes da comida com geração de imagem para preencher a foto.

A conversão deve preservar os pixels do prato: corrigir orientação, recortar sem distorcer, reduzir e comprimir. O utilitário do projeto faz isso com Sharp, sem API de IA e sem aumentar artificialmente a resolução. Os recortes são centrais e precisam de revisão visual humana. A validação de dimensões não sabe se o prato foi cortado.

```sh
npm run photo:prepare -- "caminho/da/foto.jpg" "slug-da-receita" "https://raw.githubusercontent.com/eroschagas/receitas-data/main/images/"
```

A foto ainda não precisa estar hospedada para executar o comando. O resultado aparece em `output/recipe-photos/<slug>/`, com:

- `<slug>-square.webp`: 1:1, alvo de 1200×1200.
- `<slug>-standard.webp`: 4:3, alvo de 1200×900.
- `<slug>-wide.webp`: 16:9, alvo de 1600×900.
- `images.json`: trecho a incorporar ao JSON da receita, com URLs e dimensões medidas dos arquivos gerados.

Se o original for menor, o utilitário preserva proporções e reduz o tamanho de saída em vez de ampliá-lo. Ele avisa quando alguma variante fica abaixo de 1200px de largura e recusa uma foto que não permite atingir 50.000 pixels em todos os recortes. Remove metadados EXIF, incluindo localização. A pasta de saída de cada slug deve ser nova; o comando recusa sobrescrever um lote existente. Para uma nova versão de uma foto, use outra pasta base de saída e publique os arquivos com URLs versionadas, atualizando o JSON; não dependa de uma troca imediata no cache do GitHub Raw.

Publique os três arquivos binários em `images/<slug>/` no repositório de dados. Em seguida use o trecho `images` no JSON e atualize `index.json` junto com a receita. Os arquivos devem existir em URLs públicas antes de publicar referências a eles. A criação no GitHub depende de acesso de escrita e autorização explícita do commit. Um link de anexo temporário do ChatGPT não é uma URL pública permanente para SEO.

Não é necessário guardar `images.json` nem a foto original no repositório público. Mantenha o original no seu arquivo pessoal. Não cadastre um JSON como receita até a foto estar publicada; o utilitário prepara arquivos, mas não faz upload nem altera o catálogo.

## Campos novos

Use `images.square`, `images.standard` e `images.wide`, cada um com `url`, `width` e `height`. São três arquivos/URLs distintos; não basta declarar dimensões diferentes para a mesma imagem. `imageAlt` descreve o prato pronto sem empilhar palavras-chave.

O formato anterior `image: "URL HTTPS"` continua aceito para as seis receitas existentes. Quando houver `images`, as variantes têm preferência tanto na interface quanto nos dados estruturados. O recomendado para novas receitas é preencher as três variantes.

Outros campos opcionais:

- `restMinutes`: descanso/refrigeração/espera, em minutos; padrão zero.
- `yieldText`: rendimento complementar, como `12 unidades`; `servings` continua indicando o número de porções.
- `cuisine`: culinária quando aplicável, sem inferir apenas pelo nome do prato.
- `author`: string legada ou objeto com `type` (`Person` ou `Organization`), `name` e `url` HTTPS opcional. Só informe quem realmente escreveu a receita; mantenha a fonte original separada.
- `source`: objeto com `name` e `url` HTTPS para o material usado como referência.
- `datePublished` e `dateModified`: datas reais no formato `YYYY-MM-DD`. A atualização não pode ser anterior à publicação. Não use a data de hoje automaticamente para conteúdo antigo.

Autoria, datas, culinária e fonte também aparecem na página. Tempos totais incluem descanso. `recipeYield` envia o número de porções como valor numérico em texto, e o rendimento complementar quando fornecido. O Google recebe `ImageObject` com URLs e dimensões, `HowToStep` e URLs de etapas, além de IDs canônicos quando o domínio está configurado.

## Pedido para reutilizar no GPT

> Leia `INGREDIENT_GUIDE.md`, use IDs sequenciais nos ingredientes e tokens `{{quantity:ID}}` nas quantidades das etapas. Organize a receita que enviei conforme o `recipe.schema.json` atualizado do repositório `eroschagas/receitas-data`. Use somente informações fornecidas ou verificáveis; identifique estimativas e não invente autor, datas, culinária, avaliações nem valores nutricionais. Separe tempo de preparo, cozimento e descanso. Use ingredientes com quantidades e unidades e etapas claras, incluindo temperaturas. Use a foto que anexei para produzir três recortes reais 1:1, 4:3 e 16:9, sem distorcer, ampliar artificialmente ou gerar partes do prato. Se houver execução de arquivos disponível, use o conversor `photo:prepare` do projeto; caso contrário, retorne o JSON da receita e explique que as fotos ainda precisam ser convertidas e publicadas, sem inventar URLs ou dimensões. Revise os recortes, publique as fotos em `images/<slug>/` e use as URLs públicas e dimensões reais em `images`. Escreva `imageAlt` descritivo e breve. Prepare a receita em `recipes/<categoria>/<slug>.json` e atualize `index.json`. Antes de criar qualquer commit, peça minha autorização explícita para esse commit específico.

O GPT precisa ter acesso à foto original e às ferramentas de conversão/upload naquela conversa. Apenas conhecer o schema não dá acesso aos arquivos nem à gravação no GitHub.

## Conferência

Execute `npm run recipes:audit` para conferir o conteúdo real do GitHub e listar pendências por prioridade. A auditoria valida o contrato, mas não confirma visualmente as imagens, dimensões reais hospedadas, autoria ou elegibilidade no Google. Ela não preenche campos ausentes automaticamente.

Antes de liberar a indexação, revise fotos e receitas, configure o domínio e confira as URLs públicas no [Rich Results Test](https://search.google.com/test/rich-results) e no Search Console. O site inclui imagens no sitemap, metadados sociais e permissão para prévias grandes. Essas medidas não garantem indexação nem exibição dos cards.
