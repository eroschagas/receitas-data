# Dados do À Mesa

Este repositório guarda receitas como arquivos JSON independentes. Não contém o site nem requer banco de dados ou API de inteligência artificial.

## Estrutura

```text
index.json
recipe.schema.json
recipes/
  sobremesas/
    brownie-de-chocolate.json
```

`index.json` é o catálogo de arquivos publicados. O site lê esse índice e busca cada receita no servidor. Adicionar um arquivo sem atualizar o índice não o publica no site.

## Receita de demonstração

O brownie é um mock para validar a integração. Não foi testado em cozinha; a foto é ilustrativa e deve ser substituída ou revisada antes de publicar conteúdo definitivo. Não representa avaliação ou recomendação de um usuário real.

## Como cadastrar

1. Crie um JSON em `recipes/<categoria>/<slug>.json`, seguindo `recipe.schema.json` e o exemplo existente.
2. Adicione o caminho relativo a `index.json`. Use apenas caminhos sem espaços ou acentos e termine com `.json`.
3. Confira se o `slug` é único, se os tempos e as quantidades fazem sentido e se a imagem corresponde ao prato.
4. Salve a receita e o índice juntos para evitar referências a arquivos ausentes.

O schema é gerado a partir do contrato TypeScript/Zod do site. A validação efetiva é executada no servidor; o GitHub não valida automaticamente os arquivos apenas por conter esse schema. Caso o contrato do site mude, atualize também esse arquivo.

Categorias aceitas: `Almoço e jantar`, `Café da manhã`, `Sobremesas` e `Lanches`. O nome da pasta é organizacional e não precisa ser igual ao valor de `category`. Não invente autoria, datas, notas ou informações nutricionais. Quantidades que não estiverem disponíveis na fonte devem ser identificadas como estimativas no conteúdo.

## Consumo no Next.js

No projeto do site, configure `RECIPES_JSON_URL` com a URL Raw real deste `index.json`, obtida pelo botão Raw do GitHub. O repositório precisa ser público para essa integração sem credenciais. Não coloque tokens em JSON nem no navegador.

O Next.js busca os dados no servidor e entrega HTML pronto. Nenhum deploy do site é necessário quando apenas as receitas deste repositório separado mudam. O site não mantém cache dessas requisições, mas o GitHub Raw pode levar alguns minutos para refletir atualizações por seu próprio cache. A leitura usa uma requisição para o índice e uma por receita; esta estratégia é destinada a um catálogo pequeno.
