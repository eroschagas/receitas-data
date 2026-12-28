# Ingredientes e quantidades proporcionais

Novas receitas devem cadastrar `ingredients` como objetos. O site continua lendo strings antigas, mas não tenta extrair números delas automaticamente: elas não entram no cálculo proporcional.

```json
{
  "ingredients": [
    {
      "name": "massa fresca",
      "quantity": 500,
      "unit": "g",
      "recipeSlug": "massa-fresca"
    },
    { "name": "cebola", "quantity": 0.5, "unit": null },
    {
      "name": "suco de limão",
      "quantity": null,
      "unit": null,
      "note": "a gosto"
    },
    { "name": "água", "quantity": null, "unit": null, "note": "até cobrir" }
  ]
}
```

- `name`: nome do ingrediente, sem a quantidade.
- `quantity`: número positivo, incluindo frações em decimal (`0.5` para meia unidade), ou `null` quando não existe quantidade determinada. Nunca inventar uma quantidade para ingredientes a gosto.
- `unit`: unidade original, como `g`, `kg`, `ml`, `l`, `colher de sopa` ou `pitada`; `null` para unidades contadas pelo nome, como ovos e cebolas. O cálculo não converte unidades.
- `note`: observação opcional, como `a gosto`, `até cobrir`, `opcional` ou `para o molho`.
- `recipeSlug`: referência opcional a outro preparo já cadastrado no índice. Use apenas o slug, sem URL. O site mostra o link somente quando a receita existe e não aponta para a própria receita atual. Não vincule ingredientes a preparos diferentes apenas por semelhança no nome.

O usuário escolhe um ingrediente com quantidade definida e informa a nova quantidade na mesma unidade. A proporção é `nova quantidade / quantidade original`, aplicada a todos os ingredientes numéricos. Valores `null` permanecem inalterados e não aparecem no seletor de referência. Trocar o ingrediente de referência mantém a proporção atual; restaurar volta aos valores originais. A exibição usa até seis algarismos significativos; o cálculo mantém os valores originais, sem arredondamento acumulado. Ovos podem resultar em frações: o site não arredonda automaticamente para unidades inteiras.

O ajuste serve à lista de ingredientes. Tempos, utensílios, rendimento declarado e quantidades eventualmente citadas nas instruções não são recalculados. O JSON-LD permanece com as quantidades originais e legíveis, sem objetos em `recipeIngredient`. A busca considera o nome e as observações.

Antes de publicar novos JSONs, publique também o schema atualizado. O schema aceita objetos e strings para permitir a migração sem interromper o site. Os arquivos continuam sendo consumidos exclusivamente do GitHub; arquivos preparados em `output/` são apenas material de revisão, sem uso pela aplicação.
