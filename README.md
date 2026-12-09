# Recetas

Recetas de casa en [Cooklang](https://cooklang.org/docs/spec/) (`.cook`), un formato de texto abierto.

Se editan desde el panel **Recetas** de Home Assistant ([CookCLI](https://github.com/cooklang/cookcli) como complemento), que se sincroniza con este repositorio cada 2 minutos, o directamente aquí.

## Escribir una receta

```cooklang
---
servings: 2
---
Sofríe el @calabacín{1} con @aceite de oliva{2%cucharadas} en una #sartén{} ~{5%minutos}.
```

- `@ingrediente{cantidad%unidad}`: ingrediente (sin llaves si es una sola palabra y no lleva cantidad: `@sal`).
- `#utensilio{}`: utensilio.
- `~{tiempo%unidad}`: temporizador.
- Usa los nombres de siempre («pechuga de pollo», «aceite de oliva», «arroz»…): así el ingrediente se reconoce como producto en la lista de la compra.
