# Dados do Eros Receitaria

Receitas em JSON para o site Next.js Eros Receitaria. Os dados são lidos exclusivamente deste repositório durante a renderização no servidor.

## Estrutura

```text
index.json
recipe.schema.json
RECIPE_GUIDE.md
recipes/<categoria>/<slug>.json
images/<slug>/<slug>-square.webp
images/<slug>/<slug>-standard.webp
images/<slug>/<slug>-wide.webp
```

O catálogo contém as receitas cadastradas pelo usuário. As receitas de demonstração foram removidas. Autoria, datas, avaliações, nutrientes e fotos correspondentes ao prato nunca devem ser inventados.

## Cadastrar uma receita com foto

Leia [o guia completo de receitas e fotos](RECIPE_GUIDE.md). O contrato está em [recipe.schema.json](recipe.schema.json). Leia também [ingredientes com IDs e quantidades nas etapas](INGREDIENT_GUIDE.md).

1. Organize ingredientes, etapas, tempos e rendimento a partir da receita enviada.
2. Prepare três recortes reais da foto fornecida: 1:1, 4:3 e 16:9. O utilitário `photo:prepare` está no projeto do site e corrige orientação, recorta e comprime sem ampliar artificialmente nem gerar partes do prato.
3. Revise visualmente os recortes e publique os arquivos em `images/<slug>/`. Confirme que as URLs são públicas e retornam as fotos.
4. Preencha `images.square`, `images.standard` e `images.wide`, cada um com `url`, `width` e `height` reais; escreva `imageAlt` descritivo. O campo legado `image` continua aceito nas receitas existentes.
5. Crie o JSON em `recipes/<categoria>/<slug>.json` e acrescente seu caminho relativo em `index.json`, na mesma alteração. Nenhuma receita deve apontar para fotos ainda não publicadas.
6. Informe autoria, fonte, datas e culinária somente quando conhecidas. Se houver descanso ou refrigeração, inclua esse tempo em `restMinutes`.

Os alvos do projeto são 1200×1200, 1200×900 e 1600×900; não são dimensões obrigatórias do Google. O mínimo recomendado por ele é 50.000 pixels por imagem (largura × altura). Não declare dimensões fictícias para simular recortes.

Categorias: `Almoço e jantar`, `Doces`, `Lanches`, `Bebidas` e `Preparo`. Use `Preparo` para bases e preparos básicos, como massa fresca e relish de pepino, na pasta `recipes/preparo/`. O slug deve ser único. Use nomes de arquivo sem espaços ou acentos.

O JSON Schema é gerado do contrato Zod do site. As verificações adicionais de proporção, área, datas e tempo total são executadas pelo Zod; não são todas representáveis no schema JSON. Só a presença deste arquivo não cria validação automática no GitHub.

## Consumo e publicação

O site usa `https://raw.githubusercontent.com/eroschagas/receitas-data/main/index.json`. O repositório precisa ser público para a leitura sem credenciais. Nunca coloque tokens nos JSONs.

Mudanças nas receitas deste repositório não exigem deploy do site. O cache do GitHub Raw pode levar alguns minutos para refletir alterações. O site faz uma leitura do índice e uma por receita, sem fallback local.

O GPT precisa de ferramentas de acesso aos arquivos e de escrita no GitHub para converter e publicar fotos. Anexar uma foto não a torna automaticamente pública. Antes de qualquer commit, solicite autorização explícita para aquele commit específico.

## Sabores

Leia [FLAVOR_GUIDE.md](FLAVOR_GUIDE.md) para reaproveitar uma base e variar somente recheio, cobertura ou molho. A receita `recipes/lanches/onigiri.json` usa Atum como primeiro sabor e Kani como alternativa. Ingredientes e etapas comuns não são duplicados. Receitas sem sabores continuam válidas.
