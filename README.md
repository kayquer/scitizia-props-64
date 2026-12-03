# Scitizia: 156 low-poly props in glTF/GLB with a retro 64-bit look

🇬🇧 English · 🇧🇷 [Português](README.pt-BR.md) · 🇪🇸 [Español](README.es.md)

![Mosaic of the 156 low-poly props: cones, hay bales, tires, chevron signs, fences, crates, pallets, saplings, rocks, tools, chairs, shop furniture, benches, lamp posts and hydrants](docs/props-low-poly-64-bits.jpg)

https://github.com/user-attachments/assets/b5d738ac-eb3c-40ea-8ed1-9341df787d7e

▶️ **[Watch the video on YouTube](https://www.youtube.com/watch?v=5mKvgGSDqMs)** · **[Download on itch.io](https://kkyqr.itch.io/scitizia-props-64)** (free, optional donation)

**Scitizia: 64-bit props** is a free collection of 156 low-poly scenery objects with the retro look of 64-bit consoles, ready for real-time games: rally roadside, team service park, car dealership and town. Each prop is a binary glTF 2.0 file (`.glb`) of 6.0 to 144.7 KB, with 20 to 1,408 triangles (214 on average), vertex color and one small 64×64 px texture per material, with bilinear filtering. 81 of them break: the same file holds the whole object and the pre-fractured pieces, and the catalog gives the mass, impact resistance, collider and pieces of each one, so your game's physics can knock over, throw and break the objects. The props were made for the game **Scitizia Rally Championship**; everything is generic, with no real company brand, logo or text.

## Summary

| | |
|---|---|
| Props | 156: racing and roadside 89, service park 26, dealership 17, town 24 |
| Format | binary glTF 2.0 (`.glb`), textures also as PNG |
| Triangles per prop | 20 to 1,408 (average 214) |
| Breakable | 81, with 2 to 7 pre-fractured pieces |
| Materials | metal 50, wood 31, plastic 23, plant 14, fabric 9, rubber 7, concrete 7, straw 4, stone 4, glass 4, cardboard 3 |
| Textures | one per material, 64×64 px, in grayscale (the color comes from the vertex color) |
| Scale and axes | meters, Y up, front toward +Z, origin on the ground, at the center |
| Objects | `Inteiro` (the assembled prop) and, on breakable props, `Peca_00`, `Peca_01`... |
| Machine-readable catalog | [`catalogo.json`](catalogo.json) |
| License | public domain, [CC0 1.0](LICENSE) |

## Racing and roadside

Cones, hay bales, tires, marker posts, chevron and warning signs, kilometer markers, fences, hedges, steel guard rails, roadworks and level crossing signs, telegraph poles, barriers, drums, boxes, pallets, saplings, bushes, ferns, tumbleweeds, logs and rocks: what sits at the side of a rally stage and can be run over. 89 props.

| Preview | Prop | Material | Mass | Breaks | Flies | Triangles | Used in |
|---|---|---|---|---|---|---|---|
| ![Traffic cone, low-poly plastic prop](previas/cone_transito.jpg) | **Traffic cone**<br>`cone_transito` | plastic | 3.0 kg | no | yes | 184 | racing, service park, town |
| ![Small cone, low-poly plastic prop](previas/cone_pequeno.jpg) | **Small cone**<br>`cone_pequeno` | plastic | 1.2 kg | no | yes | 108 | racing, service park |
| ![Tubular delineator, low-poly plastic prop](previas/delineador.jpg) | **Tubular delineator**<br>`delineador` | plastic | 4.0 kg | no | yes | 136 | racing, town |
| ![Small hay bale, low-poly straw prop](previas/fardo_feno.jpg) | **Small hay bale**<br>`fardo_feno` | straw | 22 kg | yes, 3 pieces (110 N·s) | yes | 68 | racing, service park |
| ![Large hay bale, low-poly straw prop](previas/fardo_feno_grande.jpg) | **Large hay bale**<br>`fardo_feno_grande` | straw | 380 kg | yes, 4 pieces (1,900 N·s) | no | 80 | racing |
| ![Hay roll, low-poly straw prop](previas/fardo_redondo.jpg) | **Hay roll**<br>`fardo_redondo` | straw | 300 kg | yes, 4 pieces (1,800 N·s) | no | 96 | racing |
| ![Stack of bales, low-poly straw prop](previas/fardos_pilha.jpg) | **Stack of bales**<br>`fardos_pilha` | straw | 66 kg | yes, 3 pieces (165 N·s) | no | 204 | racing, service park |
| ![Stack of 3 tires, low-poly rubber prop](previas/pneus_pilha_3.jpg) | **Stack of 3 tires**<br>`pneus_pilha_3` | rubber | 27 kg | yes, 3 pieces (81 N·s) | yes | 432 | racing, service park |
| ![Stack of 5 painted tires, low-poly rubber prop](previas/pneus_pilha_5.jpg) | **Stack of 5 painted tires**<br>`pneus_pilha_5` | rubber | 45 kg | yes, 5 pieces (135 N·s) | no | 720 | racing |
| ![Old tire, low-poly rubber prop](previas/pneu_velho.jpg) | **Old tire**<br>`pneu_velho` | rubber | 9.0 kg | no | yes | 144 | racing, service park, town |
| ![Tire barrier, low-poly rubber prop](previas/barreira_pneus.jpg) | **Tire barrier**<br>`barreira_pneus` | rubber | 70 kg | yes, 7 pieces (245 N·s) | no | 876 | racing |
| ![Wooden marker post, low-poly wood prop](previas/estaca_guia.jpg) | **Wooden marker post**<br>`estaca_guia` | wood | 6.0 kg | yes, 3 pieces (21 N·s) | yes | 76 | racing |
| ![Painted marker post, low-poly wood prop](previas/estaca_guia_branca.jpg) | **Painted marker post**<br>`estaca_guia_branca` | wood | 6.0 kg | yes, 2 pieces (21 N·s) | yes | 68 | racing, town |
| ![Snow stake, low-poly plastic prop](previas/estaca_neve.jpg) | **Snow stake**<br>`estaca_neve` | plastic | 2.0 kg | yes, 2 pieces (12 N·s) | yes | 72 | racing |
| ![Red marker post, low-poly wood prop](previas/baliza_vermelha.jpg) | **Red marker post**<br>`baliza_vermelha` | wood | 4.0 kg | yes, 2 pieces (14 N·s) | yes | 44 | racing |
| ![White marker post, low-poly wood prop](previas/baliza_branca.jpg) | **White marker post**<br>`baliza_branca` | wood | 4.0 kg | yes, 2 pieces (14 N·s) | yes | 44 | racing |
| ![Left-turn chevron sign, low-poly wood prop](previas/placa_chevron_esq.jpg) | **Left-turn chevron sign**<br>`placa_chevron_esq` | wood | 18 kg | yes, 4 pieces (54 N·s) | yes | 216 | racing |
| ![Right-turn chevron sign, low-poly wood prop](previas/placa_chevron_dir.jpg) | **Right-turn chevron sign**<br>`placa_chevron_dir` | wood | 18 kg | yes, 4 pieces (54 N·s) | yes | 216 | racing |
| ![Wide chevron sign, low-poly wood prop](previas/placa_chevron_tripla.jpg) | **Wide chevron sign**<br>`placa_chevron_tripla` | wood | 32 kg | yes, 5 pieces (96 N·s) | yes | 280 | racing |
| ![Kilometer marker, low-poly concrete prop](previas/baliza_km.jpg) | **Kilometer marker**<br>`baliza_km` | concrete | 90 kg | no | no | 108 | racing, town |
| ![Wooden marker, low-poly wood prop](previas/baliza_km_madeira.jpg) | **Wooden marker**<br>`baliza_km_madeira` | wood | 12 kg | yes, 2 pieces (42 N·s) | yes | 100 | racing |
| ![Warning sign, low-poly metal prop](previas/placa_atencao.jpg) | **Warning sign**<br>`placa_atencao` | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 64 | racing, town |
| ![Jump sign, low-poly metal prop](previas/placa_pulo.jpg) | **Jump sign**<br>`placa_pulo` | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 56 | racing |
| ![Dangerous curve sign, low-poly metal prop](previas/placa_curva_perigosa.jpg) | **Dangerous curve sign**<br>`placa_curva_perigosa` | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 68 | racing, town |
| ![Rustic wooden fence, low-poly wood prop](previas/cerca_madeira.jpg) | **Rustic wooden fence**<br>`cerca_madeira` | wood | 40 kg | yes, 5 pieces (120 N·s) | yes | 232 | racing |
| ![White picket fence, low-poly wood prop](previas/cerca_branca.jpg) | **White picket fence**<br>`cerca_branca` | wood | 22 kg | yes, 7 pieces (66 N·s) | yes | 240 | racing, town |
| ![Hazard tape fence, low-poly plastic prop](previas/cerca_fita.jpg) | **Hazard tape fence**<br>`cerca_fita` | plastic | 2.0 kg | yes, 4 pieces (5 N·s) | yes | 200 | racing, service park, town |
| ![Plastic mesh fence, low-poly plastic prop](previas/cerca_tela.jpg) | **Plastic mesh fence**<br>`cerca_tela` | plastic | 4.0 kg | yes, 2 pieces (12 N·s) | yes | 208 | racing, service park |
| ![Red plastic barrier, low-poly plastic prop](previas/barreira_plastico.jpg) | **Red plastic barrier**<br>`barreira_plastico` | plastic | 45 kg | no | no | 188 | racing, service park, town |
| ![White plastic barrier, low-poly plastic prop](previas/barreira_plastico_branca.jpg) | **White plastic barrier**<br>`barreira_plastico_branca` | plastic | 45 kg | no | no | 188 | racing, service park, town |
| ![Concrete barrier, low-poly concrete prop](previas/barreira_concreto.jpg) | **Concrete barrier**<br>`barreira_concreto` | concrete | 900 kg | no | no | 40 | racing, town, service park |
| ![Blue metal drum, low-poly metal prop](previas/tambor_metal.jpg) | **Blue metal drum**<br>`tambor_metal` | metal | 18 kg | no | yes | 264 | racing, service park, town |
| ![Rusty drum, low-poly metal prop](previas/tambor_enferrujado.jpg) | **Rusty drum**<br>`tambor_enferrujado` | metal | 18 kg | no | yes | 264 | racing, service park |
| ![Signal drum, low-poly plastic prop](previas/tambor_listrado.jpg) | **Signal drum**<br>`tambor_listrado` | plastic | 9.0 kg | no | yes | 216 | racing, town |
| ![Plastic drum, low-poly plastic prop](previas/tambor_plastico.jpg) | **Plastic drum**<br>`tambor_plastico` | plastic | 12 kg | no | yes | 144 | racing, service park |
| ![Wooden box, low-poly wood prop](previas/caixa_madeira.jpg) | **Wooden box**<br>`caixa_madeira` | wood | 14 kg | yes, 6 pieces (42 N·s) | yes | 720 | racing, service park, town |
| ![Large wooden crate, low-poly wood prop](previas/caixa_madeira_grande.jpg) | **Large wooden crate**<br>`caixa_madeira_grande` | wood | 40 kg | yes, 6 pieces (120 N·s) | yes | 940 | racing, service park |
| ![Cardboard box, low-poly cardboard prop](previas/caixa_papelao.jpg) | **Cardboard box**<br>`caixa_papelao` | cardboard | 2.0 kg | yes, 4 pieces (5 N·s) | yes | 68 | racing, service park, town |
| ![Large cardboard box, low-poly cardboard prop](previas/caixa_papelao_grande.jpg) | **Large cardboard box**<br>`caixa_papelao_grande` | cardboard | 4.0 kg | yes, 4 pieces (10 N·s) | yes | 68 | racing, service park, town |
| ![Stack of cardboard boxes, low-poly cardboard prop](previas/caixas_papelao_pilha.jpg) | **Stack of cardboard boxes**<br>`caixas_papelao_pilha` | cardboard | 7.0 kg | yes, 3 pieces (11 N·s) | yes | 168 | racing, service park, town |
| ![Wooden pallet, low-poly wood prop](previas/palete.jpg) | **Wooden pallet**<br>`palete` | wood | 22 kg | yes, 6 pieces (77 N·s) | yes | 376 | racing, service park, town |
| ![Stack of pallets, low-poly wood prop](previas/paletes_pilha.jpg) | **Stack of pallets**<br>`paletes_pilha` | wood | 88 kg | yes, 4 pieces (176 N·s) | no | 1,408 | racing, service park |
| ![Bush, low-poly plant prop](previas/arbusto.jpg) | **Bush**<br>`arbusto` | plant | 6.0 kg | yes, 4 pieces (18 N·s) | yes | 60 | racing, town, dealership |
| ![Flowering bush, low-poly plant prop](previas/arbusto_florido.jpg) | **Flowering bush**<br>`arbusto_florido` | plant | 6.0 kg | yes, 4 pieces (18 N·s) | yes | 200 | racing, town, dealership |
| ![Dry bush, low-poly plant prop](previas/arbusto_seco.jpg) | **Dry bush**<br>`arbusto_seco` | plant | 3.0 kg | yes, 4 pieces (9 N·s) | yes | 132 | racing |
| ![Leafy sapling, low-poly plant prop](previas/arvoreta_folhosa.jpg) | **Leafy sapling**<br>`arvoreta_folhosa` | plant | 35 kg | yes, 4 pieces (77 N·s) | yes | 108 | racing, town, dealership |
| ![Pine sapling, low-poly plant prop](previas/arvoreta_pinheiro.jpg) | **Pine sapling**<br>`arvoreta_pinheiro` | plant | 40 kg | yes, 4 pieces (88 N·s) | yes | 132 | racing |
| ![Dry sapling, low-poly plant prop](previas/arvoreta_seca.jpg) | **Dry sapling**<br>`arvoreta_seca` | plant | 18 kg | yes, 4 pieces (36 N·s) | yes | 108 | racing |
| ![Staked seedling, low-poly plant prop](previas/muda_estacada.jpg) | **Staked seedling**<br>`muda_estacada` | plant | 5.0 kg | yes, 2 pieces (10 N·s) | yes | 68 | racing, town, dealership |
| ![Small palm tree, low-poly plant prop](previas/palmeira_pequena.jpg) | **Small palm tree**<br>`palmeira_pequena` | plant | 30 kg | yes, 5 pieces (66 N·s) | yes | 124 | racing, town, dealership |
| ![Cactus, low-poly plant prop](previas/cacto.jpg) | **Cactus**<br>`cacto` | plant | 40 kg | yes, 3 pieces (100 N·s) | yes | 188 | racing |
| ![Small log, low-poly wood prop](previas/tora_pequena.jpg) | **Small log**<br>`tora_pequena` | wood | 110 kg | no | no | 80 | racing |
| ![Large log, low-poly wood prop](previas/tora_grande.jpg) | **Large log**<br>`tora_grande` | wood | 600 kg | no | no | 100 | racing |
| ![Log pile, low-poly wood prop](previas/toras_pilha.jpg) | **Log pile**<br>`toras_pilha` | wood | 1,200 kg | yes, 6 pieces (4,800 N·s) | no | 528 | racing |
| ![Tree stump, low-poly wood prop](previas/toco.jpg) | **Tree stump**<br>`toco` | wood | 220 kg | no | no | 160 | racing |
| ![Small rock, low-poly stone prop](previas/pedra_pequena.jpg) | **Small rock**<br>`pedra_pequena` | stone | 45 kg | no | no | 20 | racing, town |
| ![Medium rock, low-poly stone prop](previas/pedra_media.jpg) | **Medium rock**<br>`pedra_media` | stone | 320 kg | no | no | 40 | racing |
| ![Stone slab, low-poly stone prop](previas/pedra_achatada.jpg) | **Stone slab**<br>`pedra_achatada` | stone | 500 kg | no | no | 20 | racing, dealership |
| ![Rock pile, low-poly stone prop](previas/pedras_monte.jpg) | **Rock pile**<br>`pedras_monte` | stone | 80 kg | yes, 4 pieces (160 N·s) | no | 80 | racing |
| ![Milk churn, low-poly metal prop](previas/latao_leite.jpg) | **Milk churn**<br>`latao_leite` | metal | 9.0 kg | no | yes | 164 | racing, service park |
| ![Marker flag, low-poly plastic prop](previas/bandeira_marcacao.jpg) | **Marker flag**<br>`bandeira_marcacao` | plastic | 1.2 kg | yes, 2 pieces (4 N·s) | yes | 28 | racing |
| ![Checkered flag, low-poly fabric prop](previas/bandeira_xadrez.jpg) | **Checkered flag**<br>`bandeira_xadrez` | fabric | 1.5 kg | yes, 2 pieces (5 N·s) | yes | 164 | racing, service park |
| ![String of pennants, low-poly fabric prop](previas/bandeirolas.jpg) | **String of pennants**<br>`bandeirolas` | fabric | 3.0 kg | yes, 5 pieces (8 N·s) | yes | 116 | racing, service park, town |
| ![Countdown sign (3 bars), low-poly wood prop](previas/placa_contagem_3.jpg) | **Countdown sign (3 bars)**<br>`placa_contagem_3` | wood | 9.0 kg | yes, 2 pieces (27 N·s) | yes | 124 | racing |
| ![Countdown sign (2 bars), low-poly wood prop](previas/placa_contagem_2.jpg) | **Countdown sign (2 bars)**<br>`placa_contagem_2` | wood | 9.0 kg | yes, 2 pieces (27 N·s) | yes | 112 | racing |
| ![Countdown sign (1 bar), low-poly wood prop](previas/placa_contagem_1.jpg) | **Countdown sign (1 bar)**<br>`placa_contagem_1` | wood | 9.0 kg | yes, 2 pieces (27 N·s) | yes | 100 | racing |
| ![Scarecrow, low-poly fabric prop](previas/espantalho.jpg) | **Scarecrow**<br>`espantalho` | fabric | 12 kg | yes, 3 pieces (30 N·s) | yes | 204 | racing |
| ![Wheelbarrow, low-poly metal prop](previas/carrinho_de_mao.jpg) | **Wheelbarrow**<br>`carrinho_de_mao` | metal | 18 kg | no | yes | 256 | racing, service park, town |
| ![Striped sawhorse, low-poly wood prop](previas/cavalete_listrado.jpg) | **Striped sawhorse**<br>`cavalete_listrado` | wood | 10 kg | yes, 3 pieces (30 N·s) | yes | 172 | racing, town, service park |
| ![Roadworks sawhorse, low-poly plastic prop](previas/cavalete_obra.jpg) | **Roadworks sawhorse**<br>`cavalete_obra` | plastic | 7.0 kg | yes, 4 pieces (21 N·s) | yes | 192 | racing, town |
| ![Sandbag, low-poly fabric prop](previas/saco_areia.jpg) | **Sandbag**<br>`saco_areia` | fabric | 25 kg | no | yes | 88 | racing, service park |
| ![Sandbag wall, low-poly fabric prop](previas/sacos_areia_pilha.jpg) | **Sandbag wall**<br>`sacos_areia_pilha` | fabric | 150 kg | yes, 6 pieces (300 N·s) | no | 264 | racing, service park |
| ![Light tower, low-poly metal prop](previas/torre_iluminacao.jpg) | **Light tower**<br>`torre_iluminacao` | metal | 450 kg | no | no | 728 | racing, service park |
| ![Timing totem, low-poly metal prop](previas/totem_cronometro.jpg) | **Timing totem**<br>`totem_cronometro` | metal | 18 kg | yes, 2 pieces (108 N·s) | yes | 160 | racing, service park |
| ![Checkpoint sign, low-poly wood prop](previas/placa_ponto_controle.jpg) | **Checkpoint sign**<br>`placa_ponto_controle` | wood | 14 kg | yes, 3 pieces (42 N·s) | yes | 140 | racing, service park |
| ![Steel guard rail, low-poly metal prop](previas/guard_rail.jpg) | **Steel guard rail**<br>`guard_rail` | metal | 600 kg | yes, 3 pieces (4,200 N·s) | no | 140 | racing, town |
| ![Steel guard rail end, low-poly metal prop](previas/guard_rail_ponta.jpg) | **Steel guard rail end**<br>`guard_rail_ponta` | metal | 200 kg | yes, 3 pieces (1,400 N·s) | no | 220 | racing, town |
| ![Trailer with arrow board, low-poly metal prop](previas/painel_seta_luminosa.jpg) | **Trailer with arrow board**<br>`painel_seta_luminosa` | metal | 350 kg | yes, 2 pieces (2,800 N·s) | no | 350 | racing, town, service park |
| ![Roadworks detour sign, low-poly metal prop](previas/placa_obra_desvio.jpg) | **Roadworks detour sign**<br>`placa_obra_desvio` | metal | 14 kg | yes, 2 pieces (140 N·s) | yes | 128 | racing, town |
| ![Level crossing cross, low-poly metal prop](previas/placa_ferrovia.jpg) | **Level crossing cross**<br>`placa_ferrovia` | metal | 15 kg | yes, 2 pieces (150 N·s) | yes | 72 | racing, town |
| ![Train crossing sign, low-poly metal prop](previas/placa_cruzamento_trem.jpg) | **Train crossing sign**<br>`placa_cruzamento_trem` | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 172 | racing, town |
| ![Steep descent sign, low-poly metal prop](previas/placa_declive.jpg) | **Steep descent sign**<br>`placa_declive` | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 60 | racing, town |
| ![Narrow road sign, low-poly metal prop](previas/placa_estreitamento.jpg) | **Narrow road sign**<br>`placa_estreitamento` | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 96 | racing, town |
| ![Slippery road sign, low-poly metal prop](previas/placa_agua_pista.jpg) | **Slippery road sign**<br>`placa_agua_pista` | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 136 | racing, town |
| ![Tumbleweed, low-poly plant prop](previas/rolo_capim_seco.jpg) | **Tumbleweed**<br>`rolo_capim_seco` | plant | 1.5 kg | no | yes | 356 | racing |
| ![Large fern, low-poly plant prop](previas/samambaia.jpg) | **Large fern**<br>`samambaia` | plant | 5.0 kg | yes, 4 pieces (15 N·s) | yes | 178 | racing, town, dealership |
| ![Broad-leaf clump, low-poly plant prop](previas/touceira_tropical.jpg) | **Broad-leaf clump**<br>`touceira_tropical` | plant | 8.0 kg | yes, 4 pieces (24 N·s) | yes | 182 | racing, town, dealership |
| ![Trimmed hedge, low-poly plant prop](previas/cerca_viva.jpg) | **Trimmed hedge**<br>`cerca_viva` | plant | 60 kg | yes, 3 pieces (150 N·s) | no | 244 | racing, town |
| ![Telegraph pole, low-poly wood prop](previas/poste_telegrafo.jpg) | **Telegraph pole**<br>`poste_telegrafo` | wood | 400 kg | no | no | 448 | racing |

## Service park

Tools, jacks, compressor, generator, chairs, folding tables, water jugs, coolers, wheels, bodywork parts, tents and shelves from the team's service park. 26 props.

| Preview | Prop | Material | Mass | Breaks | Flies | Triangles | Used in |
|---|---|---|---|---|---|---|---|
| ![Toolbox, low-poly metal prop](previas/caixa_ferramentas.jpg) | **Toolbox**<br>`caixa_ferramentas` | metal | 12 kg | no | yes | 136 | service park, racing |
| ![Tool cart, low-poly metal prop](previas/carrinho_ferramentas.jpg) | **Tool cart**<br>`carrinho_ferramentas` | metal | 70 kg | no | no | 372 | service park |
| ![Hydraulic jack, low-poly metal prop](previas/macaco_hidraulico.jpg) | **Hydraulic jack**<br>`macaco_hidraulico` | metal | 32 kg | no | yes | 256 | service park |
| ![Jack stand, low-poly metal prop](previas/cavalete_mecanico.jpg) | **Jack stand**<br>`cavalete_mecanico` | metal | 6.0 kg | no | yes | 84 | service park |
| ![Air compressor, low-poly metal prop](previas/compressor.jpg) | **Air compressor**<br>`compressor` | metal | 45 kg | no | no | 376 | service park, town |
| ![Portable generator, low-poly metal prop](previas/gerador.jpg) | **Portable generator**<br>`gerador` | metal | 85 kg | no | no | 252 | service park, racing |
| ![Folding chair, low-poly metal prop](previas/cadeira_dobravel.jpg) | **Folding chair**<br>`cadeira_dobravel` | metal | 4.0 kg | no | yes | 88 | service park, racing, town |
| ![Plastic chair, low-poly plastic prop](previas/cadeira_plastico.jpg) | **Plastic chair**<br>`cadeira_plastico` | plastic | 3.0 kg | no | yes | 204 | service park, town, racing |
| ![Folding table, low-poly plastic prop](previas/mesa_dobravel.jpg) | **Folding table**<br>`mesa_dobravel` | plastic | 14 kg | no | yes | 156 | service park, racing, town |
| ![Water jug, low-poly plastic prop](previas/garrafao_agua.jpg) | **Water jug**<br>`garrafao_agua` | plastic | 20 kg | no | yes | 204 | service park, town, dealership |
| ![Fuel can, low-poly metal prop](previas/galao_combustivel.jpg) | **Fuel can**<br>`galao_combustivel` | metal | 5.0 kg | no | yes | 100 | service park, racing |
| ![Cooler, low-poly plastic prop](previas/caixa_termica.jpg) | **Cooler**<br>`caixa_termica` | plastic | 7.0 kg | no | yes | 112 | service park, town, racing |
| ![Rally wheel, low-poly rubber prop](previas/roda_rali.jpg) | **Rally wheel**<br>`roda_rali` | rubber | 18 kg | no | yes | 192 | service park, dealership, racing |
| ![Stack of wheels, low-poly rubber prop](previas/rodas_pilha.jpg) | **Stack of wheels**<br>`rodas_pilha` | rubber | 72 kg | yes, 4 pieces (216 N·s) | no | 768 | service park, racing |
| ![Spare bumper, low-poly plastic prop](previas/para_choque.jpg) | **Spare bumper**<br>`para_choque` | plastic | 6.0 kg | no | yes | 392 | service park |
| ![Spare hood, low-poly metal prop](previas/capo_reserva.jpg) | **Spare hood**<br>`capo_reserva` | metal | 12 kg | no | yes | 112 | service park |
| ![Folding tent, low-poly fabric prop](previas/tenda_dobravel.jpg) | **Folding tent**<br>`tenda_dobravel` | fabric | 30 kg | yes, 5 pieces (180 N·s) | yes | 72 | service park, racing, town |
| ![Fire extinguisher, low-poly metal prop](previas/extintor.jpg) | **Fire extinguisher**<br>`extintor` | metal | 9.0 kg | no | yes | 108 | service park, dealership, town |
| ![Bucket, low-poly plastic prop](previas/balde.jpg) | **Bucket**<br>`balde` | plastic | 1.0 kg | no | yes | 112 | service park, town, racing |
| ![Workbench, low-poly wood prop](previas/bancada_trabalho.jpg) | **Workbench**<br>`bancada_trabalho` | wood | 45 kg | no | no | 192 | service park |
| ![Parts shelf, low-poly metal prop](previas/estante_pecas.jpg) | **Parts shelf**<br>`estante_pecas` | metal | 40 kg | no | yes | 316 | service park |
| ![Plastic parts box, low-poly plastic prop](previas/caixa_pecas.jpg) | **Plastic parts box**<br>`caixa_pecas` | plastic | 3.0 kg | no | yes | 92 | service park, town |
| ![Coiled hose, low-poly plastic prop](previas/mangueira_enrolada.jpg) | **Coiled hose**<br>`mangueira_enrolada` | plastic | 8.0 kg | no | yes | 184 | service park, town |
| ![Feather flag, low-poly fabric prop](previas/bandeira_vela.jpg) | **Feather flag**<br>`bandeira_vela` | fabric | 3.0 kg | no | yes | 120 | service park, dealership, racing |
| ![Service park board, low-poly wood prop](previas/placa_parque.jpg) | **Service park board**<br>`placa_parque` | wood | 16 kg | yes, 4 pieces (48 N·s) | yes | 116 | service park, racing |
| ![Tire rack, low-poly metal prop](previas/rack_pneus.jpg) | **Tire rack**<br>`rack_pneus` | metal | 60 kg | no | no | 624 | service park, dealership |

## Dealership

Pots, sofas, armchairs, desks, totems, wheel and tire displays, turntable and office furniture for the car shop. 17 props.

| Preview | Prop | Material | Mass | Breaks | Flies | Triangles | Used in |
|---|---|---|---|---|---|---|---|
| ![Potted plant, low-poly concrete prop](previas/vaso_planta.jpg) | **Potted plant**<br>`vaso_planta` | concrete | 25 kg | no | yes | 100 | dealership, town |
| ![Tall pot with grass, low-poly concrete prop](previas/vaso_alto.jpg) | **Tall pot with grass**<br>`vaso_alto` | concrete | 40 kg | no | yes | 120 | dealership, town |
| ![Potted palm, low-poly plant prop](previas/palmeira_vaso.jpg) | **Potted palm**<br>`palmeira_vaso` | plant | 30 kg | no | yes | 80 | dealership |
| ![Two-seat sofa, low-poly fabric prop](previas/sofa.jpg) | **Two-seat sofa**<br>`sofa` | fabric | 45 kg | no | no | 344 | dealership |
| ![Armchair, low-poly fabric prop](previas/poltrona.jpg) | **Armchair**<br>`poltrona` | fabric | 25 kg | no | yes | 220 | dealership |
| ![Glass coffee table, low-poly glass prop](previas/mesa_centro_vidro.jpg) | **Glass coffee table**<br>`mesa_centro_vidro` | glass | 25 kg | yes, 4 pieces (50 N·s) | yes | 72 | dealership |
| ![Reception desk, low-poly wood prop](previas/balcao_recepcao.jpg) | **Reception desk**<br>`balcao_recepcao` | wood | 140 kg | no | no | 136 | dealership |
| ![Information totem, low-poly metal prop](previas/totem_informativo.jpg) | **Information totem**<br>`totem_informativo` | metal | 40 kg | no | yes | 124 | dealership, town |
| ![Wheel display, low-poly metal prop](previas/expositor_rodas.jpg) | **Wheel display**<br>`expositor_rodas` | metal | 35 kg | no | yes | 664 | dealership, service park |
| ![Tire tower, low-poly rubber prop](previas/expositor_pneus.jpg) | **Tire tower**<br>`expositor_pneus` | rubber | 60 kg | no | no | 672 | dealership, service park |
| ![Office chair, low-poly plastic prop](previas/cadeira_escritorio.jpg) | **Office chair**<br>`cadeira_escritorio` | plastic | 12 kg | no | yes | 292 | dealership |
| ![Salesperson desk, low-poly wood prop](previas/mesa_vendedor.jpg) | **Salesperson desk**<br>`mesa_vendedor` | wood | 50 kg | no | no | 116 | dealership |
| ![Tall stool, low-poly metal prop](previas/banqueta.jpg) | **Tall stool**<br>`banqueta` | metal | 5.0 kg | no | yes | 124 | dealership, town |
| ![Floor lamp, low-poly metal prop](previas/luminaria_chao.jpg) | **Floor lamp**<br>`luminaria_chao` | metal | 6.0 kg | no | yes | 140 | dealership |
| ![Glass partition, low-poly glass prop](previas/divisoria_vidro.jpg) | **Glass partition**<br>`divisoria_vidro` | glass | 30 kg | yes, 6 pieces (60 N·s) | yes | 60 | dealership, town |
| ![Turntable, low-poly metal prop](previas/plataforma_giratoria.jpg) | **Turntable**<br>`plataforma_giratoria` | metal | 400 kg | no | no | 336 | dealership |
| ![Rope stanchion, low-poly metal prop](previas/pedestal_corda.jpg) | **Rope stanchion**<br>`pedestal_corda` | metal | 9.0 kg | yes, 3 pieces (36 N·s) | yes | 328 | dealership |

## Town

Benches, lamp posts, trash bins, hydrants, newsstands, traffic signs without text, bus stop, traffic light and whatever else decorates the street of a village. 24 props.

| Preview | Prop | Material | Mass | Breaks | Flies | Triangles | Used in |
|---|---|---|---|---|---|---|---|
| ![Park bench, low-poly wood prop](previas/banco_praca.jpg) | **Park bench**<br>`banco_praca` | wood | 40 kg | yes, 6 pieces (160 N·s) | yes | 328 | town, dealership, service park |
| ![Street lamp, low-poly metal prop](previas/poste_luz.jpg) | **Street lamp**<br>`poste_luz` | metal | 220 kg | no | no | 144 | town, dealership |
| ![Street trash bin, low-poly metal prop](previas/lixeira.jpg) | **Street trash bin**<br>`lixeira` | metal | 15 kg | no | yes | 222 | town, dealership, service park |
| ![Wheeled trash container, low-poly plastic prop](previas/lixeira_container.jpg) | **Wheeled trash container**<br>`lixeira_container` | plastic | 14 kg | no | yes | 136 | town, service park |
| ![Fire hydrant, low-poly metal prop](previas/hidrante.jpg) | **Fire hydrant**<br>`hidrante` | metal | 90 kg | no | no | 268 | town |
| ![Magazine stand, low-poly metal prop](previas/banca_jornal.jpg) | **Magazine stand**<br>`banca_jornal` | metal | 380 kg | no | no | 400 | town |
| ![Octagonal stop sign, low-poly metal prop](previas/placa_pare.jpg) | **Octagonal stop sign**<br>`placa_pare` | metal | 10 kg | yes, 2 pieces (100 N·s) | yes | 92 | town, racing |
| ![Direction sign, low-poly metal prop](previas/placa_seta.jpg) | **Direction sign**<br>`placa_seta` | metal | 10 kg | yes, 2 pieces (100 N·s) | yes | 60 | town, racing |
| ![Circular prohibition sign, low-poly metal prop](previas/placa_proibido.jpg) | **Circular prohibition sign**<br>`placa_proibido` | metal | 10 kg | yes, 2 pieces (100 N·s) | yes | 148 | town |
| ![Traffic light, low-poly metal prop](previas/semaforo.jpg) | **Traffic light**<br>`semaforo` | metal | 130 kg | no | no | 256 | town |
| ![Bollard, low-poly concrete prop](previas/pilarete.jpg) | **Bollard**<br>`pilarete` | concrete | 60 kg | no | no | 80 | town, dealership |
| ![Concrete planter, low-poly concrete prop](previas/floreira_concreto.jpg) | **Concrete planter**<br>`floreira_concreto` | concrete | 420 kg | no | no | 116 | town, dealership |
| ![Mailbox, low-poly metal prop](previas/caixa_correio.jpg) | **Mailbox**<br>`caixa_correio` | metal | 15 kg | yes, 2 pieces (120 N·s) | yes | 120 | town |
| ![Bus shelter, low-poly metal prop](previas/ponto_onibus.jpg) | **Bus shelter**<br>`ponto_onibus` | metal | 320 kg | no | no | 152 | town |
| ![Bike rack, low-poly metal prop](previas/bicicletario.jpg) | **Bike rack**<br>`bicicletario` | metal | 30 kg | no | yes | 252 | town, dealership |
| ![Construction fence panel, low-poly metal prop](previas/grade_obra.jpg) | **Construction fence panel**<br>`grade_obra` | metal | 18 kg | no | yes | 316 | town, service park, racing |
| ![Phone booth, low-poly plastic prop](previas/orelhao.jpg) | **Phone booth**<br>`orelhao` | plastic | 50 kg | no | no | 224 | town |
| ![Shopping cart, low-poly metal prop](previas/carrinho_compras.jpg) | **Shopping cart**<br>`carrinho_compras` | metal | 14 kg | no | yes | 324 | town |
| ![Parking meter, low-poly metal prop](previas/parquimetro.jpg) | **Parking meter**<br>`parquimetro` | metal | 25 kg | no | yes | 92 | town |
| ![Market crate with fruit, low-poly wood prop](previas/caixote_feira.jpg) | **Market crate with fruit**<br>`caixote_feira` | wood | 9.0 kg | yes, 5 pieces (27 N·s) | yes | 652 | town, racing |
| ![Wooden barrel, low-poly wood prop](previas/barril_madeira.jpg) | **Wooden barrel**<br>`barril_madeira` | wood | 50 kg | yes, 4 pieces (250 N·s) | no | 216 | town, racing, service park |
| ![Bottle crate, low-poly glass prop](previas/engradado_garrafas.jpg) | **Bottle crate**<br>`engradado_garrafas` | glass | 14 kg | yes, 4 pieces (42 N·s) | yes | 620 | town, service park |
| ![Glass panel on a stand, low-poly glass prop](previas/painel_vidro.jpg) | **Glass panel on a stand**<br>`painel_vidro` | glass | 22 kg | yes, 4 pieces (44 N·s) | yes | 88 | town, service park |
| ![Ceramic pot, low-poly concrete prop](previas/vaso_ceramica.jpg) | **Ceramic pot**<br>`vaso_ceramica` | concrete | 18 kg | yes, 4 pieces (54 N·s) | yes | 120 | town, dealership |

## Folders

- `modelos/<id>.glb`: the prop ready for real-time use, with the `Inteiro` object and, on breakable props, the `Peca_NN` pieces.
- `texturas/prop_<material>.png`: the 64×64 px textures of each material (the same ones embedded in the `.glb` files).
- `previas/<id>.jpg`: a three-quarter view of each prop.
- `catalogo.json`: all props with category, material, mass, resistance, pieces, collider, dimensions, triangles and file paths.
- `docs/`: cover image.

## How to use the models

- Meters, Y axis up. The front of the prop points to +Z. The origin is on the ground, at the center of the base.
- The `Inteiro` object is the assembled prop. On breakable props, the pieces `Peca_00`, `Peca_01`... come in the same file, each with its origin at its own center and positioned where it sits in the assembled prop: hide the pieces while the prop is whole.
- The color is in the vertex color (`COLOR_0`) and each material's texture is gray: the material multiplies the two. Matte materials match the look: simple diffuse, bilinear filtering and distance fog.
- Many identical props in one scene: draw with instancing (one draw call per prop type).

Example in JavaScript, with the glTF loader of your 3D web library:

```js
const catalogo = await (await fetch("catalogo.json")).json();
const def = catalogo.props.find((p) => p.id === "caixa_madeira");
const glb = await carregadorGltf.loadAsync(def.arquivo);
const inteiro = glb.scene.getObjectByName("Inteiro");
const pecas = glb.scene.children.filter((o) => o.name.startsWith("Peca_"));
for (const p of pecas) p.visible = false; // they only show up when the prop breaks
cena.add(glb.scene);
```

## Physics: knocking over, throwing and breaking

The catalog gives what the physics needs for each prop:

- `massa` (kg) and `voa` (light enough to go flying when a car hits it); `fixo` (only on those planted in the ground, like the telegraph pole): a fixed body, which stops the car and does not move;
- `colisor`: a simple shape in the prop's space, `caixa` (`centro`, `meia` = half-extents), `cilindro` (`centro`, `raio`, `meiaAltura`) or `esfera` (`centro`, `raio`);
- `quebra` and `resistencia`: the impulse, in N·s (kg·m/s), that breaks the prop. A simple rule that works well: at each physics step, if `mass × the prop's velocity change in the step` exceeds the `resistencia`, the prop breaks;
- `pedacos`: for each piece, the `centro` in the prop's space, the half-extents of the box (`meia`) and the `massa`. When it breaks, remove the whole prop's body and create one body per piece at the rotated position of the prop (prop position + rotation × `centro`), with the prop's velocity (plus its spin) and a small push away from the center. Light pieces can disappear after a few seconds.

Tips from the game where the props were born:

- Create the props asleep and without gravity, a few centimeters above the ground, and turn gravity on only when something touches them: this way hundreds of props at the roadside cost nothing until they are hit, and the thin ones (stakes, signs, saplings) do not topple on their own on a slope.
- Pieces do not need to collide with each other or with whole props: only with the ground and the cars.
- The car's suspension rays should ignore the props, so the car does not "climb" onto a cone.
- Heavy ones (logs, hay rolls, concrete barriers, rocks) hold the car back; light ones (cones, cardboard boxes, stakes) hardly slow it down.

## Frequently asked questions

**What format are the props in?**
In binary glTF 2.0 (`.glb`), one file per prop, with meshes, material and texture embedded. The textures are also available as loose PNG files in the `texturas/` folder.

**Can I import them into any game engine or 3D program?**
Yes, into any engine, web library or 3D editor that reads glTF 2.0. There are no proprietary extensions: only meshes, vertex color, a simple material and a PNG texture.

**Can I use them in a commercial game?**
Yes. The props are in the public domain (CC0 1.0): use, modify and redistribute without asking for permission or giving credit. Credit is welcome (see [`CITATION.cff`](CITATION.cff)).

**Do the props carry brands or company text?**
No. Signs, totems, newsstands and packaging are generic, with no real company logo, brand or text.

**How do I know which ones break and into how many pieces?**
In [`catalogo.json`](catalogo.json): `quebra`, `resistencia`, `pecas` and the `pedacos` list of each prop. In the tables above, the Breaks column shows the number of pieces and the resistance.

**How were they made?**
By script, one prop per recipe, with chamfered shapes, vertex color and small textures painted per material; the pieces come from the model's groups (planks, boxes of a stack) or from slices of the whole object.

## License

[CC0 1.0 Universal](LICENSE): public domain.

## How to cite

The citation metadata is in [`CITATION.cff`](CITATION.cff).
