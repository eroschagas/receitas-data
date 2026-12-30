# Receitas com sabores

Use sabores quando uma receita compartilha a mesma base e muda apenas uma parte do preparo, como recheio, cobertura ou molho. O título e o slug identificam o prato, por exemplo `Onigiri` e `onigiri`. Não crie uma receita independente para cada recheio.

## Contrato

- `ingredients`, `steps` e `tips` na raiz contêm somente a base compartilhada. Não cite atum, kani ou outros ingredientes exclusivos de um sabor nas instruções comuns.
- `flavors` é opcional. Quando usado, contém de 1 a 20 objetos com `id` textual único, `name`, `ingredients`, `steps` e `tips` opcionais. Cada sabor acrescenta somente o que muda. Os nomes são curtos, como `Atum` e `Kani`.
- O **primeiro sabor da lista é sempre o selecionado inicial**, tanto no HTML SSR quanto ao abrir novamente a página. A última aba visitada não substitui essa regra.
- `flavorStepIndex` é obrigatório com `flavors` e proibido sem ele. Indica onde inserir as etapas do sabor na lista de etapas comuns. É um índice começando em zero: `0` antes da primeira etapa, `1` depois da primeira, até `steps.length` para inserir no final.
- Ingredientes têm IDs **únicos na receita inteira**. Numere primeiro a base a partir de 1, depois cada sabor na ordem de `flavors`, sem lacunas nem repetições. Não reinicie em 1 dentro do sabor. Se alterar a ordem ou a quantidade de ingredientes, atualize todos os IDs e tokens na mesma alteração.
- Etapas comuns só podem referenciar IDs da base. Etapas de um sabor podem referenciar a base e os ingredientes desse próprio sabor; nunca os de outro sabor.
- Toda quantidade determinada nas etapas usa `{{quantity:ID}}`. O token inclui a unidade. Ingredientes a gosto continuam com `quantity: null`, sem tokens. Cortar em quatro partes é uma divisão operacional e não muda com a proporção.

## Exemplo parcial

Este trecho mostra os campos de composição, não substitui os demais campos obrigatórios da receita, como foto, descrição, tempos e rendimento.

```json
{
  "ingredients": [
    {
      "id": 1,
      "name": "shari",
      "quantity": 500,
      "unit": "g",
      "recipeSlug": "shari"
    },
    { "id": 2, "name": "alga nori", "quantity": 1, "unit": "folha" },
    {
      "id": 3,
      "name": "furikake",
      "quantity": 10,
      "unit": "g",
      "note": "opcional"
    }
  ],
  "steps": [
    { "title": "Corte o nori", "text": "Corte o nori em tiras e reserve." },
    {
      "title": "Monte o onigiri",
      "text": "Recheie o shari com o sabor escolhido e modele."
    }
  ],
  "flavorStepIndex": 1,
  "flavors": [
    {
      "id": "atum",
      "name": "Atum",
      "ingredients": [
        { "id": 4, "name": "atum em óleo", "quantity": 1, "unit": "lata" },
        { "id": 5, "name": "maionese", "quantity": 20, "unit": "g" }
      ],
      "steps": [
        {
          "title": "Prepare o atum",
          "text": "Escorra {{quantity:4}} de atum e misture com {{quantity:5}} de maionese."
        }
      ]
    },
    {
      "id": "kani",
      "name": "Kani",
      "ingredients": [
        { "id": 6, "name": "kanis", "quantity": 5, "unit": null },
        { "id": 7, "name": "maionese", "quantity": 20, "unit": "g" },
        {
          "id": 8,
          "name": "sriracha",
          "quantity": null,
          "unit": null,
          "note": "a gosto"
        }
      ],
      "steps": [
        {
          "title": "Prepare o kani",
          "text": "Desfie {{quantity:6}} kanis e corte os fios em quatro partes. Misture com {{quantity:7}} de maionese e sriracha a gosto."
        }
      ]
    }
  ]
}
```

## Exibição e validação

As abas atualizam os ingredientes e o preparo do sabor. O seletor de referência considera a base mais o sabor ativo; a mesma proporção é aplicada à lista e às etapas. Cada sabor mantém seus checks, referência, quantidade e abertura das dicas em um cookie próprio da receita. Receitas sem sabores continuam com o contrato e o cookie anteriores.

O SSR entrega a receita completa com o primeiro sabor. O JSON-LD contém somente a base mais o sabor ativo e acompanha a proporção, sem misturar opções mutuamente exclusivas. O título, a URL canônica e a entrada no sitemap continuam sendo os da receita principal; os sabores não criam novas URLs. A busca considera os nomes e ingredientes de todos os sabores.

Não atribua à foto um sabor que ela não mostra: mantenha as URLs e a descrição reais. Não invente ingredientes, quantidades, autoria ou datas. A proporção considera o rendimento da base; informe as quantidades de cada sabor para esse mesmo rendimento.

Antes de publicar, valide com o Zod do site. O JSON Schema registra o formato e as descrições, mas não expressa integralmente IDs globais, limites do índice de inserção ou referências entre listas. A receita completa de exemplo está em `recipes/lanches/onigiri.json`. A aplicação continua consumindo somente o GitHub.
