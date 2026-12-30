# Ingredientes e quantidades proporcionais

Para receitas com sabores, leia [FLAVOR_GUIDE.md](FLAVOR_GUIDE.md). A sequência dos IDs abrange a base e todos os sabores: primeiro `ingredients` da raiz, depois `flavors[].ingredients` na ordem dos sabores. Não reinicie a numeração dentro do sabor. A base só referencia a base; cada sabor referencia a base ou seus próprios ingredientes.

Novas receitas devem cadastrar `ingredients` como objetos com `id` obrigatório. Os IDs são locais a cada receita: use 1, 2, 3... na ordem da lista, sem repetir nem pular números. Duas receitas diferentes podem começar no ID 1. O schema de publicação recusa ingredientes sem ID, IDs repetidos, fora de ordem ou com lacunas.

```json
{
  "ingredients": [
    {
      "id": 1,
      "name": "massa fresca",
      "quantity": 500,
      "unit": "g",
      "recipeSlug": "massa-fresca"
    },
    { "id": 2, "name": "cebola", "quantity": 0.5, "unit": null },
    {
      "id": 3,
      "name": "suco de limão",
      "quantity": null,
      "unit": null,
      "note": "a gosto"
    },
    {
      "id": 4,
      "name": "água",
      "quantity": null,
      "unit": null,
      "note": "até cobrir"
    }
  ],
  "steps": [
    {
      "title": "Prepare os ingredientes",
      "text": "Fatie {{quantity:2}} cebola. Cozinhe {{quantity:1}} de massa fresca. Adicione suco de limão a gosto e água até cobrir. Deixe descansar por 10 minutos."
    }
  ]
}
```

- `id`: inteiro positivo e sequencial. É a referência do ingrediente nas etapas e no seletor; nunca use a posição do array como referência. Se reorganizar a lista, renumere e atualize todos os tokens na mesma alteração.
- `name`: nome do ingrediente, sem a quantidade.
- `quantity`: número positivo, incluindo frações em decimal (`0.5` para meia unidade), ou `null` quando não existe quantidade determinada. Nunca inventar uma quantidade para ingredientes a gosto.
- `unit`: unidade original, como `g`, `kg`, `ml`, `l`, `colher de sopa` ou `pitada`; `null` para unidades contadas pelo nome, como ovos e cebolas. O cálculo não converte unidades.
- `note`: observação opcional, como `a gosto`, `até cobrir`, `opcional` ou `para o molho`.
- `recipeSlug`: referência opcional a outro preparo já cadastrado no índice. Use apenas o slug, sem URL. O site mostra o link somente quando a receita existe e não aponta para a própria receita atual. Não vincule ingredientes a preparos diferentes apenas por semelhança no nome.

O usuário escolhe um ingrediente com quantidade definida e informa a nova quantidade na mesma unidade. A proporção é `nova quantidade / quantidade original`, aplicada a todos os ingredientes numéricos. Valores `null` permanecem inalterados e não aparecem no seletor de referência. Trocar o ingrediente de referência mantém a proporção atual; restaurar volta aos valores originais. A exibição usa até seis algarismos significativos; o cálculo mantém os valores originais, sem arredondamento acumulado. Ovos podem resultar em frações: o site não arredonda automaticamente para unidades inteiras.

## Quantidades nas instruções

Qualquer quantidade de ingrediente em `steps[].text` ou `steps[].title` deve usar `{{quantity:ID}}`. O token é substituído pelo número calculado e pela unidade declarada; para `unit: null`, ele produz apenas o número. Exemplo: `Adicione {{quantity:1}} de farinha` resulta em `Adicione 400 g de farinha` na proporção original. Não repita `g`, `ml` ou outra unidade depois do token.

Não escreva `400 g de farinha`, `1/2 cebola` ou `dois ovos` nas etapas: use o token do ingrediente correspondente. Nomes iguais com usos diferentes precisam de IDs diferentes, como o shoyu da proteína e o shoyu do molho. Confira o nome, a quantidade e a observação para escolher o ID correto. Se apenas parte de uma quantidade for usada em etapas distintas, cadastre as partes como ingredientes separados com IDs e observações próprias; não vincule cada etapa à quantidade total.

Não use tokens para ingredientes `quantity: null`. Escreva `a gosto`, `quanto baste` ou `até cobrir` normalmente. Tempos, temperaturas, dimensões, quantidades de utensílios e divisões operacionais (como cortar em quatro partes) continuam como texto literal e não são multiplicados. O rendimento declarado também não é alterado automaticamente.

O Zod verifica a sequência dos IDs, a sintaxe dos tokens, a existência da referência e se a quantidade é numérica. Também rejeita unidades duplicadas após os tokens, medidas fixas comuns e contagens reconhecíveis pelos nomes dos ingredientes. A correspondência culinária entre cada ingrediente e sua etapa ainda exige revisão: nenhum validador interpreta com certeza toda frase possível.

O site compartilha a mesma proporção entre lista e instruções. Restaurar ou limpar a seleção restaura ambas. O HTML inicial e o JSON-LD resolvem os tokens usando as quantidades originais: nunca publique `{{quantity:ID}}` literalmente no conteúdo renderizado ou nos dados estruturados do Google. A busca considera o nome e as observações.

Antes de publicar novos JSONs, publique também o schema atualizado. As regras entre campos, como verificar que um ID existe em outra lista, não são inteiramente expressáveis em JSON Schema padrão; execute a validação Zod do site antes da publicação. A leitura temporária de receitas antigas sem IDs existe apenas para compatibilidade durante a propagação do cache; não use esse formato em cadastros novos nem use tokens sem IDs explícitos. Os arquivos continuam sendo consumidos exclusivamente do GitHub; arquivos preparados em `output/` são apenas material de revisão, sem uso pela aplicação.
