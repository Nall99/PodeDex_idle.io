# ★ PokéIdle Pokédex

Dashboard em **pixel art** para consultar os pokémon do PokéIdle: atributos, golpes, chances de captura e informações de PvP, tudo em uma única página.

🔗 **Demo:** https://nall99.github.io/PodeDex_idle.io/

## Funcionalidades

- **Busca** por nome do pokémon ou do golpe, com sugestão de nomes enquanto você digita.
- **Ordenação** por total, HP, ATK, DEF, SP.ATK, SP.DEF, SPD, melhor dano/s, nº da Dex, nome ou preço NPC (crescente ou decrescente).
- **Filtros** por tipo (um ou mais), forma de captura e alcance PvP.
- **Painel de detalhes** do pokémon selecionado:
  - barras de atributos e gráfico radar;
  - tipos, nível de hunt, forma de captura, alcance e passiva PvP, preço NPC;
  - chance de captura e número de derrotas por ball (Poké, Great, Super, Ultra e Beast).
- **Tabela de golpes** com ordenação por poder, cooldown, dano/s ou nível, filtro por categoria (E/F) e destaque do golpe com maior dano/s.
- **Tema claro e escuro**, com botão para alternar.
- Layout responsivo (funciona no celular).

## Como usar

Não precisa instalar nada. Basta abrir o `index.html` no navegador ou acessar a página publicada no GitHub Pages.

## Estrutura

```
.
├── index.html   # dashboard completo (HTML, CSS, JS, dados e sprites)
└── README.md
```

Tudo fica em um único arquivo (cerca de 2,5 MB): os dados do CSV e os sprites estão embutidos em base64, então a página funciona sem servidor e sem depender de sites externos. Só as fontes pixeladas (Press Start 2P e VT323) vêm do Google Fonts; sem internet, o navegador usa uma fonte monoespaçada no lugar.

## Publicar no GitHub Pages

```bash
git init
git add .
git commit -m "dashboard"
git branch -M main
git remote add origin https://github.com/Nall99/PodeDex_idle.io.git
git push -u origin main
```

Depois, no repositório: **Settings > Pages > Build and deployment > Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`.

## Atualizar os dados

Os dados vêm do arquivo `pokeidle-pokedex-2026-11-26.csv` (exportado em 26/11/2026) e estão embutidos no `index.html`. Para usar uma versão nova do CSV, é preciso gerar o `index.html` de novo com os dados atualizados.

## Créditos

- Sprites dos pokémon: [PokéAPI/sprites](https://github.com/PokeAPI/sprites).
- Fontes: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) e [VT323](https://fonts.google.com/specimen/VT323), do Google Fonts.
- Pokémon e seus nomes e imagens são marcas e propriedades da Nintendo, Game Freak e The Pokémon Company. Este é um projeto de fã, sem fins lucrativos e sem vínculo com essas empresas.
