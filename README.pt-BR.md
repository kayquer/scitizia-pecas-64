# Car Parts Low Poly 3D Models: 190 peças de carro low poly com níveis de preparação (glTF/GLB, CC0)

🇬🇧 [English](README.md) · 🇧🇷 **Português** · 🇪🇸 [Español](README.es.md)

![Peças de carro low poly sobre uma base de grama: turbina, câmbio, gaiola de segurança, aerofólio, discos de freio e as demais peças no nível 5](docs/cover.jpg)

⬇️ **[Baixe o zip na página do pacote](https://kkyqr.itch.io/car-parts-low-poly-3d-models)** (grátis, doação opcional)

**Car Parts Low Poly 3D Models** é uma coleção gratuita de **190 peças de carro em 3D low poly**, com visual retrô de 64 bits, prontas para jogos de corrida, oficina e preparação: **31 tipos de peça** (motor, turbo, transmissão, suspensão, freios, carroceria e conversões), cada uma da **peça original de fábrica** a **cinco níveis de preparação** (rua, esportivo, competição, rali e preparação total), mais **4 peças especiais** de prêmio. São 190 arquivos glTF 2.0 binários (`.glb`) de 6,1 a 107,1 KB, com 24 a 1.480 triângulos (414 em média), cor por vértice e texturas de 64 × 64 px com filtro "nearest". Desenhos genéricos, sem nenhuma marca real.

![Mosaico com as 190 peças de carro low poly, do original de fábrica à preparação total](docs/all-models.jpg)

## Resumo

| | |
|---|---|
| Modelos | 190: 31 tipos de peça × níveis (fábrica, n1 a n5) + 4 especiais |
| Seções | motor: admissão e escapamento (18) · motor: preparação interna (25) · motor: injeção eletrônica (6) · turbo e compressor (18) · transmissão (25) · suspensão e chassi (38) · freios (24) · carroceria e aerodinâmica (24) · conversões (12) |
| Formato | glTF 2.0 binário (`.glb`), um modelo por arquivo, texturas embutidas (também em PNG em `textures/`) |
| Triângulos | 24 a 1.480 por peça (média 414) |
| Tamanho | 6,1 a 107,1 KB por arquivo, com as texturas embutidas |
| Níveis | De fábrica (`stock`), Rua (`n1`), Esportivo (`n2`), Competição (`n3`), Rali (`n4`), Preparação total (`n5`), Especial (`special`) |
| Materiais | fosco, brilho, carbono, borracha e luz (lentes); a cor vem da cor por vértice e as 4 texturas cinza de 64 × 64 px dão o grão |
| Escala e eixos | metros, Y para cima, centrada em X/Z, base em y = 0 |
| Catálogo | [`catalog.json`](catalog.json): tipo, nível, nome, seção, arquivo, triângulos, medidas e materiais de cada peça, em inglês e português |
| Autor | Kayque Rotondo |
| Licença | domínio público, [CC0 1.0](LICENSE) |

## Como usar

- Metros, eixo Y para cima. Cada arquivo tem um nó só, centrado em X/Z com a base em y = 0: serve para vitrine de oficina, loja de peças, inventário, tela de melhoria ou para montar sobre um carro.
- As cores estão na cor por vértice (com um sombreado leve já assado); as texturas são cinza e só dão o grão. Ligue a cor por vértice no material se o seu programa não ligar sozinho.
- As texturas usam filtro "nearest" na ampliação, o que dá o pixel nítido de perto do visual de 64 bits.
- Os níveis de uma mesma peça têm o mesmo enquadramento: dá para trocar o arquivo e animar a melhoria no lugar.

Exemplo em JavaScript, com o carregador de glTF da sua biblioteca web 3D:

```js
const turbo = (await gltfLoader.loadAsync("models/turbocharger/turbocharger_n3.glb")).scene;
turbo.traverse((o) => { if (o.isMesh) o.material.vertexColors = true; });
showcase.add(turbo);
```

## Motor: admissão e escapamento

![Mosaico das peças de motor: admissão e escapamento em todos os níveis](docs/engine-intake-and-exhaust.jpg)

### Filtro de ar

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/air_filter/air_filter_stock.png" width="110" alt="Filtro de ar de fábrica, peça de carro low poly (filtro de ar, nível de fábrica)"> | De fábrica<br>`stock` | **Filtro de ar de fábrica**<br>[`air_filter_stock.glb`](models/air_filter/air_filter_stock.glb) | 180 | 52 cm × 17 cm × 33 cm | 14,8 KB |
| <img src="previews/air_filter/air_filter_n1.png" width="110" alt="Filtro esportivo de painel, peça de carro low poly (filtro de ar, nível rua)"> | Rua<br>`n1` | **Filtro esportivo de painel**<br>[`air_filter_n1.glb`](models/air_filter/air_filter_n1.glb) | 152 | 30 cm × 6 cm × 22 cm | 15,3 KB |
| <img src="previews/air_filter/air_filter_n2.png" width="110" alt="Filtro de alto fluxo lavável, peça de carro low poly (filtro de ar, nível esportivo)"> | Esportivo<br>`n2` | **Filtro de alto fluxo lavável**<br>[`air_filter_n2.glb`](models/air_filter/air_filter_n2.glb) | 180 | 37 cm × 15 cm × 15 cm | 14,1 KB |
| <img src="previews/air_filter/air_filter_n3.png" width="110" alt="Filtro cônico com tomada de ar frio, peça de carro low poly (filtro de ar, nível competição)"> | Competição<br>`n3` | **Filtro cônico com tomada de ar frio**<br>[`air_filter_n3.glb`](models/air_filter/air_filter_n3.glb) | 224 | 39 cm × 22 cm × 26 cm | 17,4 KB |
| <img src="previews/air_filter/air_filter_n4.png" width="110" alt="Caixa de ar fechada, peça de carro low poly (filtro de ar, nível rali)"> | Rali<br>`n4` | **Caixa de ar fechada**<br>[`air_filter_n4.glb`](models/air_filter/air_filter_n4.glb) | 292 | 43 cm × 22 cm × 26 cm | 23,2 KB |
| <img src="previews/air_filter/air_filter_n5.png" width="110" alt="Admissão de competição com tomada dinâmica, peça de carro low poly (filtro de ar, nível preparação total)"> | Preparação total<br>`n5` | **Admissão de competição com tomada dinâmica**<br>[`air_filter_n5.glb`](models/air_filter/air_filter_n5.glb) | 316 | 46 cm × 38 cm × 26 cm | 25,2 KB |

### Coletor de escape

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/exhaust_header/exhaust_header_stock.png" width="110" alt="Coletor de escape de fábrica, peça de carro low poly (coletor de escape, nível de fábrica)"> | De fábrica<br>`stock` | **Coletor de escape de fábrica**<br>[`exhaust_header_stock.glb`](models/exhaust_header/exhaust_header_stock.glb) | 308 | 42 cm × 34 cm × 15 cm | 23,3 KB |
| <img src="previews/exhaust_header/exhaust_header_n1.png" width="110" alt="Coletor dimensionado 4x1, peça de carro low poly (coletor de escape, nível rua)"> | Rua<br>`n1` | **Coletor dimensionado 4x1**<br>[`exhaust_header_n1.glb`](models/exhaust_header/exhaust_header_n1.glb) | 412 | 42 cm × 29 cm × 19 cm | 29,9 KB |
| <img src="previews/exhaust_header/exhaust_header_n2.png" width="110" alt="Coletor 4x2x1, peça de carro low poly (coletor de escape, nível esportivo)"> | Esportivo<br>`n2` | **Coletor 4x2x1**<br>[`exhaust_header_n2.glb`](models/exhaust_header/exhaust_header_n2.glb) | 488 | 42 cm × 46 cm × 19 cm | 34,4 KB |
| <img src="previews/exhaust_header/exhaust_header_n3.png" width="110" alt="Coletor 4x2x1 em inox, peça de carro low poly (coletor de escape, nível competição)"> | Competição<br>`n3` | **Coletor 4x2x1 em inox**<br>[`exhaust_header_n3.glb`](models/exhaust_header/exhaust_header_n3.glb) | 488 | 42 cm × 49 cm × 19 cm | 34,6 KB |
| <img src="previews/exhaust_header/exhaust_header_n4.png" width="110" alt="Coletor de competição em inox, peça de carro low poly (coletor de escape, nível rali)"> | Rali<br>`n4` | **Coletor de competição em inox**<br>[`exhaust_header_n4.glb`](models/exhaust_header/exhaust_header_n4.glb) | 512 | 42 cm × 52 cm × 19 cm | 36,1 KB |
| <img src="previews/exhaust_header/exhaust_header_n5.png" width="110" alt="Coletor de competição de tubos longos, peça de carro low poly (coletor de escape, nível preparação total)"> | Preparação total<br>`n5` | **Coletor de competição de tubos longos**<br>[`exhaust_header_n5.glb`](models/exhaust_header/exhaust_header_n5.glb) | 608 | 42 cm × 55 cm × 19 cm | 44,1 KB |

### Escapamento

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/exhaust_system/exhaust_system_stock.png" width="110" alt="Escapamento de fábrica, peça de carro low poly (escapamento, nível de fábrica)"> | De fábrica<br>`stock` | **Escapamento de fábrica**<br>[`exhaust_system_stock.glb`](models/exhaust_system/exhaust_system_stock.glb) | 144 | 1,00 m × 19 cm × 20 cm | 11,4 KB |
| <img src="previews/exhaust_system/exhaust_system_n1.png" width="110" alt="Escapamento esportivo (abafador direto), peça de carro low poly (escapamento, nível rua)"> | Rua<br>`n1` | **Escapamento esportivo (abafador direto)**<br>[`exhaust_system_n1.glb`](models/exhaust_system/exhaust_system_n1.glb) | 284 | 1,00 m × 16 cm × 17 cm | 19,0 KB |
| <img src="previews/exhaust_system/exhaust_system_n2.png" width="110" alt="Escapamento dimensionado, peça de carro low poly (escapamento, nível esportivo)"> | Esportivo<br>`n2` | **Escapamento dimensionado**<br>[`exhaust_system_n2.glb`](models/exhaust_system/exhaust_system_n2.glb) | 284 | 1,02 m × 18 cm × 18 cm | 19,0 KB |
| <img src="previews/exhaust_system/exhaust_system_n3.png" width="110" alt="Escapamento dimensionado em inox, peça de carro low poly (escapamento, nível competição)"> | Competição<br>`n3` | **Escapamento dimensionado em inox**<br>[`exhaust_system_n3.glb`](models/exhaust_system/exhaust_system_n3.glb) | 364 | 1,04 m × 19 cm × 20 cm | 24,8 KB |
| <img src="previews/exhaust_system/exhaust_system_n4.png" width="110" alt="Escapamento de competição, peça de carro low poly (escapamento, nível rali)"> | Rali<br>`n4` | **Escapamento de competição**<br>[`exhaust_system_n4.glb`](models/exhaust_system/exhaust_system_n4.glb) | 376 | 1,06 m × 24 cm × 21 cm | 31,2 KB |
| <img src="previews/exhaust_system/exhaust_system_n5.png" width="110" alt="Escapamento de competição em titânio, peça de carro low poly (escapamento, nível preparação total)"> | Preparação total<br>`n5` | **Escapamento de competição em titânio**<br>[`exhaust_system_n5.glb`](models/exhaust_system/exhaust_system_n5.glb) | 376 | 1,08 m × 25 cm × 22 cm | 31,2 KB |

## Motor: preparação interna

![Mosaico das peças de motor: preparação interna em todos os níveis](docs/engine-internal-tuning.jpg)

### Comando de válvulas

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/camshaft/camshaft_stock.png" width="110" alt="Comando de válvulas de fábrica, peça de carro low poly (comando de válvulas, nível de fábrica)"> | De fábrica<br>`stock` | **Comando de válvulas de fábrica**<br>[`camshaft_stock.glb`](models/camshaft/camshaft_stock.glb) | 704 | 48 cm × 12 cm × 12 cm | 45,7 KB |
| <img src="previews/camshaft/camshaft_n1.png" width="110" alt="Comando de rua (graduação suave), peça de carro low poly (comando de válvulas, nível rua)"> | Rua<br>`n1` | **Comando de rua (graduação suave)**<br>[`camshaft_n1.glb`](models/camshaft/camshaft_n1.glb) | 704 | 48 cm × 12 cm × 12 cm | 45,7 KB |
| <img src="previews/camshaft/camshaft_n2.png" width="110" alt="Comando esportivo, peça de carro low poly (comando de válvulas, nível esportivo)"> | Esportivo<br>`n2` | **Comando esportivo**<br>[`camshaft_n2.glb`](models/camshaft/camshaft_n2.glb) | 704 | 48 cm × 12 cm × 12 cm | 45,7 KB |
| <img src="previews/camshaft/camshaft_n3.png" width="110" alt="Comando bravo, peça de carro low poly (comando de válvulas, nível competição)"> | Competição<br>`n3` | **Comando bravo**<br>[`camshaft_n3.glb`](models/camshaft/camshaft_n3.glb) | 832 | 49 cm × 12 cm × 12 cm | 55,1 KB |
| <img src="previews/camshaft/camshaft_n4.png" width="110" alt="Comando de competição, peça de carro low poly (comando de válvulas, nível rali)"> | Rali<br>`n4` | **Comando de competição**<br>[`camshaft_n4.glb`](models/camshaft/camshaft_n4.glb) | 880 | 49 cm × 12 cm × 12 cm | 58,3 KB |
| <img src="previews/camshaft/camshaft_n5.png" width="110" alt="Comando de alta graduação, peça de carro low poly (comando de válvulas, nível preparação total)"> | Preparação total<br>`n5` | **Comando de alta graduação**<br>[`camshaft_n5.glb`](models/camshaft/camshaft_n5.glb) | 928 | 49 cm × 12 cm × 12 cm | 61,6 KB |
| <img src="previews/camshaft/camshaft_special.png" width="110" alt="Comando da série especial (prêmio), peça de carro low poly (comando de válvulas, nível especial)"> | Especial<br>`special` | **Comando da série especial (prêmio)**<br>[`camshaft_special.glb`](models/camshaft/camshaft_special.glb) | 1.016 | 49 cm × 12 cm × 12 cm | 67,0 KB |

### Volante do motor

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/flywheel/flywheel_stock.png" width="110" alt="Volante do motor de fábrica, peça de carro low poly (volante do motor, nível de fábrica)"> | De fábrica<br>`stock` | **Volante do motor de fábrica**<br>[`flywheel_stock.glb`](models/flywheel/flywheel_stock.glb) | 496 | 30 cm × 7 cm × 30 cm | 34,4 KB |
| <img src="previews/flywheel/flywheel_n1.png" width="110" alt="Volante aliviado, peça de carro low poly (volante do motor, nível rua)"> | Rua<br>`n1` | **Volante aliviado**<br>[`flywheel_n1.glb`](models/flywheel/flywheel_n1.glb) | 624 | 30 cm × 6 cm × 30 cm | 41,7 KB |
| <img src="previews/flywheel/flywheel_n2.png" width="110" alt="Volante de aço leve, peça de carro low poly (volante do motor, nível esportivo)"> | Esportivo<br>`n2` | **Volante de aço leve**<br>[`flywheel_n2.glb`](models/flywheel/flywheel_n2.glb) | 688 | 30 cm × 5 cm × 30 cm | 45,4 KB |
| <img src="previews/flywheel/flywheel_n3.png" width="110" alt="Volante de aço leve balanceado, peça de carro low poly (volante do motor, nível competição)"> | Competição<br>`n3` | **Volante de aço leve balanceado**<br>[`flywheel_n3.glb`](models/flywheel/flywheel_n3.glb) | 896 | 30 cm × 5 cm × 30 cm | 59,9 KB |
| <img src="previews/flywheel/flywheel_n4.png" width="110" alt="Volante de cromo-molibdênio, peça de carro low poly (volante do motor, nível rali)"> | Rali<br>`n4` | **Volante de cromo-molibdênio**<br>[`flywheel_n4.glb`](models/flywheel/flywheel_n4.glb) | 960 | 30 cm × 4 cm × 30 cm | 63,6 KB |
| <img src="previews/flywheel/flywheel_n5.png" width="110" alt="Volante de competição em alumínio, peça de carro low poly (volante do motor, nível preparação total)"> | Preparação total<br>`n5` | **Volante de competição em alumínio**<br>[`flywheel_n5.glb`](models/flywheel/flywheel_n5.glb) | 960 | 30 cm × 4 cm × 30 cm | 63,6 KB |

### Cárter

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/oil_pan/oil_pan_stock.png" width="110" alt="Cárter de fábrica, peça de carro low poly (cárter, nível de fábrica)"> | De fábrica<br>`stock` | **Cárter de fábrica**<br>[`oil_pan_stock.glb`](models/oil_pan/oil_pan_stock.glb) | 280 | 50 cm × 15 cm × 30 cm | 22,1 KB |
| <img src="previews/oil_pan/oil_pan_n1.png" width="110" alt="Cárter com chicanas, peça de carro low poly (cárter, nível rua)"> | Rua<br>`n1` | **Cárter com chicanas**<br>[`oil_pan_n1.glb`](models/oil_pan/oil_pan_n1.glb) | 280 | 50 cm × 15 cm × 30 cm | 22,1 KB |
| <img src="previews/oil_pan/oil_pan_n2.png" width="110" alt="Cárter aletado com chicanas, peça de carro low poly (cárter, nível esportivo)"> | Esportivo<br>`n2` | **Cárter aletado com chicanas**<br>[`oil_pan_n2.glb`](models/oil_pan/oil_pan_n2.glb) | 340 | 50 cm × 15 cm × 30 cm | 27,2 KB |
| <img src="previews/oil_pan/oil_pan_n3.png" width="110" alt="Cárter ampliado com portinholas, peça de carro low poly (cárter, nível competição)"> | Competição<br>`n3` | **Cárter ampliado com portinholas**<br>[`oil_pan_n3.glb`](models/oil_pan/oil_pan_n3.glb) | 352 | 50 cm × 19 cm × 30 cm | 28,3 KB |
| <img src="previews/oil_pan/oil_pan_n4.png" width="110" alt="Cárter de competição com portinholas, peça de carro low poly (cárter, nível rali)"> | Rali<br>`n4` | **Cárter de competição com portinholas**<br>[`oil_pan_n4.glb`](models/oil_pan/oil_pan_n4.glb) | 364 | 50 cm × 19 cm × 30 cm | 29,3 KB |
| <img src="previews/oil_pan/oil_pan_n5.png" width="110" alt="Cárter seco, peça de carro low poly (cárter, nível preparação total)"> | Preparação total<br>`n5` | **Cárter seco**<br>[`oil_pan_n5.glb`](models/oil_pan/oil_pan_n5.glb) | 628 | 72 cm × 31 cm × 38 cm | 50,9 KB |

### Radiador

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/radiator/radiator_stock.png" width="110" alt="Radiador de fábrica, peça de carro low poly (radiador, nível de fábrica)"> | De fábrica<br>`stock` | **Radiador de fábrica**<br>[`radiator_stock.glb`](models/radiator/radiator_stock.glb) | 252 | 77 cm × 39 cm × 10 cm | 24,5 KB |
| <img src="previews/radiator/radiator_n1.png" width="110" alt="Radiador de alumínio, peça de carro low poly (radiador, nível rua)"> | Rua<br>`n1` | **Radiador de alumínio**<br>[`radiator_n1.glb`](models/radiator/radiator_n1.glb) | 252 | 81 cm × 41 cm × 10 cm | 24,5 KB |
| <img src="previews/radiator/radiator_n2.png" width="110" alt="Radiador de alumínio com radiador de óleo, peça de carro low poly (radiador, nível esportivo)"> | Esportivo<br>`n2` | **Radiador de alumínio com radiador de óleo**<br>[`radiator_n2.glb`](models/radiator/radiator_n2.glb) | 288 | 85 cm × 43 cm × 11 cm | 27,5 KB |
| <img src="previews/radiator/radiator_n3.png" width="110" alt="Radiador de alta capacidade, peça de carro low poly (radiador, nível competição)"> | Competição<br>`n3` | **Radiador de alta capacidade**<br>[`radiator_n3.glb`](models/radiator/radiator_n3.glb) | 252 | 89 cm × 45 cm × 11 cm | 25,6 KB |
| <img src="previews/radiator/radiator_n4.png" width="110" alt="Radiador de alta capacidade com radiador de óleo, peça de carro low poly (radiador, nível rali)"> | Rali<br>`n4` | **Radiador de alta capacidade com radiador de óleo**<br>[`radiator_n4.glb`](models/radiator/radiator_n4.glb) | 288 | 93 cm × 47 cm × 13 cm | 28,6 KB |
| <img src="previews/radiator/radiator_n5.png" width="110" alt="Arrefecimento de competição (radiador duplo e eletroventilador), peça de carro low poly (radiador, nível preparação total)"> | Preparação total<br>`n5` | **Arrefecimento de competição (radiador duplo e eletroventilador)**<br>[`radiator_n5.glb`](models/radiator/radiator_n5.glb) | 416 | 93 cm × 47 cm × 24 cm | 39,3 KB |

## Motor: injeção eletrônica

![Mosaico das peças de motor: injeção eletrônica em todos os níveis](docs/engine-electronic-fuel-injection.jpg)

### Módulo de injeção

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/engine_control_unit/engine_control_unit_stock.png" width="110" alt="Módulo de injeção de fábrica, peça de carro low poly (módulo de injeção, nível de fábrica)"> | De fábrica<br>`stock` | **Módulo de injeção de fábrica**<br>[`engine_control_unit_stock.glb`](models/engine_control_unit/engine_control_unit_stock.glb) | 148 | 42 cm × 6 cm × 15 cm | 14,2 KB |
| <img src="previews/engine_control_unit/engine_control_unit_n1.png" width="110" alt="Remapeamento (estágio 1), peça de carro low poly (módulo de injeção, nível rua)"> | Rua<br>`n1` | **Remapeamento (estágio 1)**<br>[`engine_control_unit_n1.glb`](models/engine_control_unit/engine_control_unit_n1.glb) | 262 | 42 cm × 6 cm × 21 cm | 24,1 KB |
| <img src="previews/engine_control_unit/engine_control_unit_n2.png" width="110" alt="Remapeamento (estágio 2), peça de carro low poly (módulo de injeção, nível esportivo)"> | Esportivo<br>`n2` | **Remapeamento (estágio 2)**<br>[`engine_control_unit_n2.glb`](models/engine_control_unit/engine_control_unit_n2.glb) | 282 | 42 cm × 6 cm × 21 cm | 25,5 KB |
| <img src="previews/engine_control_unit/engine_control_unit_n3.png" width="110" alt="Remapeamento (estágio 3), peça de carro low poly (módulo de injeção, nível competição)"> | Competição<br>`n3` | **Remapeamento (estágio 3)**<br>[`engine_control_unit_n3.glb`](models/engine_control_unit/engine_control_unit_n3.glb) | 302 | 42 cm × 6 cm × 21 cm | 27,9 KB |
| <img src="previews/engine_control_unit/engine_control_unit_n4.png" width="110" alt="Injeção programável, peça de carro low poly (módulo de injeção, nível rali)"> | Rali<br>`n4` | **Injeção programável**<br>[`engine_control_unit_n4.glb`](models/engine_control_unit/engine_control_unit_n4.glb) | 216 | 44 cm × 8 cm × 26 cm | 20,6 KB |
| <img src="previews/engine_control_unit/engine_control_unit_n5.png" width="110" alt="Injeção programável com controle de largada, peça de carro low poly (módulo de injeção, nível preparação total)"> | Preparação total<br>`n5` | **Injeção programável com controle de largada**<br>[`engine_control_unit_n5.glb`](models/engine_control_unit/engine_control_unit_n5.glb) | 342 | 45 cm × 8 cm × 33 cm | 29,6 KB |

## Turbo e compressor

![Mosaico das peças de turbo e compressor em todos os níveis](docs/turbo-and-supercharger.jpg)

### Turbina

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/turbocharger/turbocharger_stock.png" width="110" alt="Turbina de fábrica, peça de carro low poly (turbina, nível de fábrica)"> | De fábrica<br>`stock` | **Turbina de fábrica**<br>[`turbocharger_stock.glb`](models/turbocharger/turbocharger_stock.glb) | 668 | 30 cm × 21 cm × 25 cm | 42,9 KB |
| <img src="previews/turbocharger/turbocharger_n1.png" width="110" alt="Turbina recalibrada (mais pressão), peça de carro low poly (turbina, nível rua)"> | Rua<br>`n1` | **Turbina recalibrada (mais pressão)**<br>[`turbocharger_n1.glb`](models/turbocharger/turbocharger_n1.glb) | 668 | 33 cm × 23 cm × 27 cm | 42,9 KB |
| <img src="previews/turbocharger/turbocharger_n2.png" width="110" alt="Turbina maior de rolamento, peça de carro low poly (turbina, nível esportivo)"> | Esportivo<br>`n2` | **Turbina maior de rolamento**<br>[`turbocharger_n2.glb`](models/turbocharger/turbocharger_n2.glb) | 668 | 35 cm × 24 cm × 29 cm | 42,9 KB |
| <img src="previews/turbocharger/turbocharger_n3.png" width="110" alt="Turbina de alta vazão, peça de carro low poly (turbina, nível competição)"> | Competição<br>`n3` | **Turbina de alta vazão**<br>[`turbocharger_n3.glb`](models/turbocharger/turbocharger_n3.glb) | 684 | 38 cm × 29 cm × 31 cm | 44,1 KB |
| <img src="previews/turbocharger/turbocharger_n4.png" width="110" alt="Turbina de alta vazão com válvula de alívio externa, peça de carro low poly (turbina, nível rali)"> | Rali<br>`n4` | **Turbina de alta vazão com válvula de alívio externa**<br>[`turbocharger_n4.glb`](models/turbocharger/turbocharger_n4.glb) | 732 | 40 cm × 31 cm × 35 cm | 46,8 KB |
| <img src="previews/turbocharger/turbocharger_n5.png" width="110" alt="Turbina de dupla entrada, peça de carro low poly (turbina, nível preparação total)"> | Preparação total<br>`n5` | **Turbina de dupla entrada**<br>[`turbocharger_n5.glb`](models/turbocharger/turbocharger_n5.glb) | 744 | 43 cm × 33 cm × 37 cm | 47,8 KB |

### Intercooler

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/intercooler/intercooler_stock.png" width="110" alt="Intercooler de fábrica, peça de carro low poly (intercooler, nível de fábrica)"> | De fábrica<br>`stock` | **Intercooler de fábrica**<br>[`intercooler_stock.glb`](models/intercooler/intercooler_stock.glb) | 272 | 64 cm × 20 cm × 20 cm | 26,6 KB |
| <img src="previews/intercooler/intercooler_n1.png" width="110" alt="Intercooler maior, peça de carro low poly (intercooler, nível rua)"> | Rua<br>`n1` | **Intercooler maior**<br>[`intercooler_n1.glb`](models/intercooler/intercooler_n1.glb) | 272 | 70 cm × 22 cm × 20 cm | 26,6 KB |
| <img src="previews/intercooler/intercooler_n2.png" width="110" alt="Intercooler frontal, peça de carro low poly (intercooler, nível esportivo)"> | Esportivo<br>`n2` | **Intercooler frontal**<br>[`intercooler_n2.glb`](models/intercooler/intercooler_n2.glb) | 272 | 90 cm × 24 cm × 20 cm | 26,6 KB |
| <img src="previews/intercooler/intercooler_n3.png" width="110" alt="Intercooler frontal de colmeia grossa, peça de carro low poly (intercooler, nível competição)"> | Competição<br>`n3` | **Intercooler frontal de colmeia grossa**<br>[`intercooler_n3.glb`](models/intercooler/intercooler_n3.glb) | 272 | 94 cm × 26 cm × 22 cm | 27,7 KB |
| <img src="previews/intercooler/intercooler_n4.png" width="110" alt="Intercooler frontal de competição, peça de carro low poly (intercooler, nível rali)"> | Rali<br>`n4` | **Intercooler frontal de competição**<br>[`intercooler_n4.glb`](models/intercooler/intercooler_n4.glb) | 272 | 98 cm × 27 cm × 22 cm | 27,7 KB |
| <img src="previews/intercooler/intercooler_n5.png" width="110" alt="Intercooler frontal com borrifador de água, peça de carro low poly (intercooler, nível preparação total)"> | Preparação total<br>`n5` | **Intercooler frontal com borrifador de água**<br>[`intercooler_n5.glb`](models/intercooler/intercooler_n5.glb) | 456 | 100 cm × 29 cm × 32 cm | 39,5 KB |

### Compressor mecânico

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/supercharger/supercharger_stock.png" width="110" alt="Compressor mecânico de fábrica, peça de carro low poly (compressor mecânico, nível de fábrica)"> | De fábrica<br>`stock` | **Compressor mecânico de fábrica**<br>[`supercharger_stock.glb`](models/supercharger/supercharger_stock.glb) | 164 | 41 cm × 12 cm × 22 cm | 14,5 KB |
| <img src="previews/supercharger/supercharger_n1.png" width="110" alt="Compressor de lóbulos de baixa pressão, peça de carro low poly (compressor mecânico, nível rua)"> | Rua<br>`n1` | **Compressor de lóbulos de baixa pressão**<br>[`supercharger_n1.glb`](models/supercharger/supercharger_n1.glb) | 248 | 38 cm × 21 cm × 18 cm | 19,9 KB |
| <img src="previews/supercharger/supercharger_n2.png" width="110" alt="Compressor de lóbulos, peça de carro low poly (compressor mecânico, nível esportivo)"> | Esportivo<br>`n2` | **Compressor de lóbulos**<br>[`supercharger_n2.glb`](models/supercharger/supercharger_n2.glb) | 260 | 42 cm × 21 cm × 18 cm | 20,9 KB |
| <img src="previews/supercharger/supercharger_n3.png" width="110" alt="Compressor de lóbulos com intercooler, peça de carro low poly (compressor mecânico, nível competição)"> | Competição<br>`n3` | **Compressor de lóbulos com intercooler**<br>[`supercharger_n3.glb`](models/supercharger/supercharger_n3.glb) | 312 | 46 cm × 28 cm × 22 cm | 29,9 KB |
| <img src="previews/supercharger/supercharger_n4.png" width="110" alt="Compressor de parafuso, peça de carro low poly (compressor mecânico, nível rali)"> | Rali<br>`n4` | **Compressor de parafuso**<br>[`supercharger_n4.glb`](models/supercharger/supercharger_n4.glb) | 468 | 50 cm × 22 cm × 20 cm | 29,6 KB |
| <img src="previews/supercharger/supercharger_n5.png" width="110" alt="Compressor de parafuso com intercooler, peça de carro low poly (compressor mecânico, nível preparação total)"> | Preparação total<br>`n5` | **Compressor de parafuso com intercooler**<br>[`supercharger_n5.glb`](models/supercharger/supercharger_n5.glb) | 508 | 50 cm × 29 cm × 23 cm | 36,6 KB |

## Transmissão

![Mosaico das peças de transmissão em todos os níveis](docs/transmission.jpg)

### Embreagem

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/clutch/clutch_stock.png" width="110" alt="Embreagem de fábrica, peça de carro low poly (embreagem, nível de fábrica)"> | De fábrica<br>`stock` | **Embreagem de fábrica**<br>[`clutch_stock.glb`](models/clutch/clutch_stock.glb) | 584 | 25 cm × 8 cm × 25 cm | 43,0 KB |
| <img src="previews/clutch/clutch_n1.png" width="110" alt="Embreagem reforçada (disco orgânico), peça de carro low poly (embreagem, nível rua)"> | Rua<br>`n1` | **Embreagem reforçada (disco orgânico)**<br>[`clutch_n1.glb`](models/clutch/clutch_n1.glb) | 632 | 25 cm × 8 cm × 25 cm | 46,2 KB |
| <img src="previews/clutch/clutch_n2.png" width="110" alt="Embreagem de platô reforçado, peça de carro low poly (embreagem, nível esportivo)"> | Esportivo<br>`n2` | **Embreagem de platô reforçado**<br>[`clutch_n2.glb`](models/clutch/clutch_n2.glb) | 632 | 25 cm × 8 cm × 25 cm | 46,2 KB |
| <img src="previews/clutch/clutch_n3.png" width="110" alt="Embreagem cerametálica, peça de carro low poly (embreagem, nível competição)"> | Competição<br>`n3` | **Embreagem cerametálica**<br>[`clutch_n3.glb`](models/clutch/clutch_n3.glb) | 688 | 25 cm × 8 cm × 25 cm | 52,5 KB |
| <img src="previews/clutch/clutch_n4.png" width="110" alt="Embreagem bidisco cerametálica, peça de carro low poly (embreagem, nível rali)"> | Rali<br>`n4` | **Embreagem bidisco cerametálica**<br>[`clutch_n4.glb`](models/clutch/clutch_n4.glb) | 952 | 25 cm × 9 cm × 25 cm | 70,7 KB |
| <img src="previews/clutch/clutch_n5.png" width="110" alt="Embreagem multidisco de competição, peça de carro low poly (embreagem, nível preparação total)"> | Preparação total<br>`n5` | **Embreagem multidisco de competição**<br>[`clutch_n5.glb`](models/clutch/clutch_n5.glb) | 1.480 | 20 cm × 12 cm × 20 cm | 107,1 KB |

### Câmbio

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/gearbox/gearbox_stock.png" width="110" alt="Câmbio de fábrica, peça de carro low poly (câmbio, nível de fábrica)"> | De fábrica<br>`stock` | **Câmbio de fábrica**<br>[`gearbox_stock.glb`](models/gearbox/gearbox_stock.glb) | 276 | 57 cm × 58 cm × 35 cm | 24,1 KB |
| <img src="previews/gearbox/gearbox_n1.png" width="110" alt="Câmbio com relações mais curtas, peça de carro low poly (câmbio, nível rua)"> | Rua<br>`n1` | **Câmbio com relações mais curtas**<br>[`gearbox_n1.glb`](models/gearbox/gearbox_n1.glb) | 288 | 57 cm × 55 cm × 35 cm | 25,1 KB |
| <img src="previews/gearbox/gearbox_n2.png" width="110" alt="Câmbio de relações fechadas, peça de carro low poly (câmbio, nível esportivo)"> | Esportivo<br>`n2` | **Câmbio de relações fechadas**<br>[`gearbox_n2.glb`](models/gearbox/gearbox_n2.glb) | 288 | 57 cm × 52 cm × 35 cm | 25,1 KB |
| <img src="previews/gearbox/gearbox_n3.png" width="110" alt="Câmbio de engates retos, peça de carro low poly (câmbio, nível competição)"> | Competição<br>`n3` | **Câmbio de engates retos**<br>[`gearbox_n3.glb`](models/gearbox/gearbox_n3.glb) | 432 | 57 cm × 49 cm × 35 cm | 35,5 KB |
| <img src="previews/gearbox/gearbox_n4.png" width="110" alt="Câmbio sequencial de engates retos, peça de carro low poly (câmbio, nível rali)"> | Rali<br>`n4` | **Câmbio sequencial de engates retos**<br>[`gearbox_n4.glb`](models/gearbox/gearbox_n4.glb) | 494 | 57 cm × 62 cm × 35 cm | 36,6 KB |
| <img src="previews/gearbox/gearbox_n5.png" width="110" alt="Câmbio sequencial com borboletas, peça de carro low poly (câmbio, nível preparação total)"> | Preparação total<br>`n5` | **Câmbio sequencial com borboletas**<br>[`gearbox_n5.glb`](models/gearbox/gearbox_n5.glb) | 542 | 61 cm × 62 cm × 38 cm | 43,4 KB |
| <img src="previews/gearbox/gearbox_special.png" width="110" alt="Câmbio de engate rápido reforçado (prêmio), peça de carro low poly (câmbio, nível especial)"> | Especial<br>`special` | **Câmbio de engate rápido reforçado (prêmio)**<br>[`gearbox_special.glb`](models/gearbox/gearbox_special.glb) | 542 | 61 cm × 62 cm × 38 cm | 43,5 KB |

### Diferencial

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/differential/differential_stock.png" width="110" alt="Diferencial de fábrica, peça de carro low poly (diferencial, nível de fábrica)"> | De fábrica<br>`stock` | **Diferencial de fábrica**<br>[`differential_stock.glb`](models/differential/differential_stock.glb) | 584 | 59 cm × 24 cm × 29 cm | 37,4 KB |
| <img src="previews/differential/differential_n1.png" width="110" alt="Autoblocante viscoso, peça de carro low poly (diferencial, nível rua)"> | Rua<br>`n1` | **Autoblocante viscoso**<br>[`differential_n1.glb`](models/differential/differential_n1.glb) | 584 | 59 cm × 24 cm × 29 cm | 37,4 KB |
| <img src="previews/differential/differential_n2.png" width="110" alt="Autoblocante mecânico de 1 via, peça de carro low poly (diferencial, nível esportivo)"> | Esportivo<br>`n2` | **Autoblocante mecânico de 1 via**<br>[`differential_n2.glb`](models/differential/differential_n2.glb) | 620 | 59 cm × 24 cm × 30 cm | 40,4 KB |
| <img src="previews/differential/differential_n3.png" width="110" alt="Autoblocante mecânico de 1,5 via, peça de carro low poly (diferencial, nível competição)"> | Competição<br>`n3` | **Autoblocante mecânico de 1,5 via**<br>[`differential_n3.glb`](models/differential/differential_n3.glb) | 632 | 59 cm × 24 cm × 30 cm | 41,4 KB |
| <img src="previews/differential/differential_n4.png" width="110" alt="Autoblocante de 2 vias, peça de carro low poly (diferencial, nível rali)"> | Rali<br>`n4` | **Autoblocante de 2 vias**<br>[`differential_n4.glb`](models/differential/differential_n4.glb) | 644 | 59 cm × 24 cm × 30 cm | 44,2 KB |
| <img src="previews/differential/differential_n5.png" width="110" alt="Autoblocante de 2 vias com rampas reguláveis, peça de carro low poly (diferencial, nível preparação total)"> | Preparação total<br>`n5` | **Autoblocante de 2 vias com rampas reguláveis**<br>[`differential_n5.glb`](models/differential/differential_n5.glb) | 688 | 59 cm × 25 cm × 33 cm | 47,0 KB |

### Semieixos e homocinéticas

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_stock.png" width="110" alt="Semieixos e homocinéticas de fábrica, peça de carro low poly (semieixos e homocinéticas, nível de fábrica)"> | De fábrica<br>`stock` | **Semieixos e homocinéticas de fábrica**<br>[`driveshafts_cv_joints_stock.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_stock.glb) | 616 | 94 cm × 12 cm × 12 cm | 45,1 KB |
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_n1.png" width="110" alt="Homocinéticas reforçadas, peça de carro low poly (semieixos e homocinéticas, nível rua)"> | Rua<br>`n1` | **Homocinéticas reforçadas**<br>[`driveshafts_cv_joints_n1.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_n1.glb) | 616 | 94 cm × 12 cm × 12 cm | 45,1 KB |
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_n2.png" width="110" alt="Semieixos reforçados, peça de carro low poly (semieixos e homocinéticas, nível esportivo)"> | Esportivo<br>`n2` | **Semieixos reforçados**<br>[`driveshafts_cv_joints_n2.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_n2.glb) | 616 | 94 cm × 12 cm × 12 cm | 45,1 KB |
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_n3.png" width="110" alt="Semieixos tratados com homocinéticas reforçadas, peça de carro low poly (semieixos e homocinéticas, nível competição)"> | Competição<br>`n3` | **Semieixos tratados com homocinéticas reforçadas**<br>[`driveshafts_cv_joints_n3.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_n3.glb) | 680 | 94 cm × 12 cm × 12 cm | 49,9 KB |
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_n4.png" width="110" alt="Semieixos de cromo-molibdênio, peça de carro low poly (semieixos e homocinéticas, nível rali)"> | Rali<br>`n4` | **Semieixos de cromo-molibdênio**<br>[`driveshafts_cv_joints_n4.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_n4.glb) | 680 | 94 cm × 12 cm × 12 cm | 49,9 KB |
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_n5.png" width="110" alt="Semieixos de competição com homocinéticas de rali, peça de carro low poly (semieixos e homocinéticas, nível preparação total)"> | Preparação total<br>`n5` | **Semieixos de competição com homocinéticas de rali**<br>[`driveshafts_cv_joints_n5.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_n5.glb) | 680 | 94 cm × 12 cm × 12 cm | 49,9 KB |

## Suspensão e chassi

![Mosaico das peças de suspensão e chassi em todos os níveis](docs/suspension-and-chassis.jpg)

### Molas

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/springs/springs_stock.png" width="110" alt="Molas de fábrica, peça de carro low poly (molas, nível de fábrica)"> | De fábrica<br>`stock` | **Molas de fábrica**<br>[`springs_stock.glb`](models/springs/springs_stock.glb) | 566 | 15 cm × 26 cm × 15 cm | 36,6 KB |
| <img src="previews/springs/springs_n1.png" width="110" alt="Molas esportivas, peça de carro low poly (molas, nível rua)"> | Rua<br>`n1` | **Molas esportivas**<br>[`springs_n1.glb`](models/springs/springs_n1.glb) | 566 | 15 cm × 24 cm × 15 cm | 36,6 KB |
| <img src="previews/springs/springs_n2.png" width="110" alt="Molas de competição, peça de carro low poly (molas, nível esportivo)"> | Esportivo<br>`n2` | **Molas de competição**<br>[`springs_n2.glb`](models/springs/springs_n2.glb) | 606 | 15 cm × 24 cm × 15 cm | 38,7 KB |
| <img src="previews/springs/springs_n3.png" width="110" alt="Molas de rali, peça de carro low poly (molas, nível competição)"> | Competição<br>`n3` | **Molas de rali**<br>[`springs_n3.glb`](models/springs/springs_n3.glb) | 646 | 15 cm × 26 cm × 15 cm | 41,0 KB |
| <img src="previews/springs/springs_n4.png" width="110" alt="Molas de rali de curso longo, peça de carro low poly (molas, nível rali)"> | Rali<br>`n4` | **Molas de rali de curso longo**<br>[`springs_n4.glb`](models/springs/springs_n4.glb) | 932 | 15 cm × 36 cm × 15 cm | 57,4 KB |
| <img src="previews/springs/springs_n5.png" width="110" alt="Molas progressivas de rali, peça de carro low poly (molas, nível preparação total)"> | Preparação total<br>`n5` | **Molas progressivas de rali**<br>[`springs_n5.glb`](models/springs/springs_n5.glb) | 1.012 | 15 cm × 38 cm × 15 cm | 61,9 KB |

### Amortecedores

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/shock_absorbers/shock_absorbers_stock.png" width="110" alt="Amortecedores de fábrica, peça de carro low poly (amortecedores, nível de fábrica)"> | De fábrica<br>`stock` | **Amortecedores de fábrica**<br>[`shock_absorbers_stock.glb`](models/shock_absorbers/shock_absorbers_stock.glb) | 180 | 5 cm × 53 cm × 5 cm | 19,7 KB |
| <img src="previews/shock_absorbers/shock_absorbers_n1.png" width="110" alt="Amortecedores pressurizados, peça de carro low poly (amortecedores, nível rua)"> | Rua<br>`n1` | **Amortecedores pressurizados**<br>[`shock_absorbers_n1.glb`](models/shock_absorbers/shock_absorbers_n1.glb) | 220 | 6 cm × 53 cm × 6 cm | 21,9 KB |
| <img src="previews/shock_absorbers/shock_absorbers_n2.png" width="110" alt="Amortecedores com regulagem de 1 via, peça de carro low poly (amortecedores, nível esportivo)"> | Esportivo<br>`n2` | **Amortecedores com regulagem de 1 via**<br>[`shock_absorbers_n2.glb`](models/shock_absorbers/shock_absorbers_n2.glb) | 252 | 7 cm × 53 cm × 8 cm | 23,8 KB |
| <img src="previews/shock_absorbers/shock_absorbers_n3.png" width="110" alt="Amortecedores de 2 vias, peça de carro low poly (amortecedores, nível competição)"> | Competição<br>`n3` | **Amortecedores de 2 vias**<br>[`shock_absorbers_n3.glb`](models/shock_absorbers/shock_absorbers_n3.glb) | 284 | 7 cm × 53 cm × 9 cm | 24,5 KB |
| <img src="previews/shock_absorbers/shock_absorbers_n4.png" width="110" alt="Amortecedores de 2 vias com reservatório, peça de carro low poly (amortecedores, nível rali)"> | Rali<br>`n4` | **Amortecedores de 2 vias com reservatório**<br>[`shock_absorbers_n4.glb`](models/shock_absorbers/shock_absorbers_n4.glb) | 336 | 12 cm × 53 cm × 9 cm | 27,7 KB |
| <img src="previews/shock_absorbers/shock_absorbers_n5.png" width="110" alt="Amortecedores de 3 vias de rali, peça de carro low poly (amortecedores, nível preparação total)"> | Preparação total<br>`n5` | **Amortecedores de 3 vias de rali**<br>[`shock_absorbers_n5.glb`](models/shock_absorbers/shock_absorbers_n5.glb) | 432 | 22 cm × 53 cm × 13 cm | 34,4 KB |
| <img src="previews/shock_absorbers/shock_absorbers_special.png" width="110" alt="Amortecedores com válvulas sob medida (prêmio), peça de carro low poly (amortecedores, nível especial)"> | Especial<br>`special` | **Amortecedores com válvulas sob medida (prêmio)**<br>[`shock_absorbers_special.glb`](models/shock_absorbers/shock_absorbers_special.glb) | 432 | 22 cm × 53 cm × 13 cm | 34,4 KB |

### Barras estabilizadoras

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/anti_roll_bars/anti_roll_bars_stock.png" width="110" alt="Barras estabilizadoras de fábrica, peça de carro low poly (barras estabilizadoras, nível de fábrica)"> | De fábrica<br>`stock` | **Barras estabilizadoras de fábrica**<br>[`anti_roll_bars_stock.glb`](models/anti_roll_bars/anti_roll_bars_stock.glb) | 284 | 65 cm × 20 cm × 26 cm | 24,2 KB |
| <img src="previews/anti_roll_bars/anti_roll_bars_n1.png" width="110" alt="Barras mais grossas, peça de carro low poly (barras estabilizadoras, nível rua)"> | Rua<br>`n1` | **Barras mais grossas**<br>[`anti_roll_bars_n1.glb`](models/anti_roll_bars/anti_roll_bars_n1.glb) | 284 | 65 cm × 20 cm × 26 cm | 24,2 KB |
| <img src="previews/anti_roll_bars/anti_roll_bars_n2.png" width="110" alt="Barras reguláveis, peça de carro low poly (barras estabilizadoras, nível esportivo)"> | Esportivo<br>`n2` | **Barras reguláveis**<br>[`anti_roll_bars_n2.glb`](models/anti_roll_bars/anti_roll_bars_n2.glb) | 452 | 65 cm × 20 cm × 27 cm | 35,9 KB |
| <img src="previews/anti_roll_bars/anti_roll_bars_n3.png" width="110" alt="Barras reguláveis tubulares, peça de carro low poly (barras estabilizadoras, nível competição)"> | Competição<br>`n3` | **Barras reguláveis tubulares**<br>[`anti_roll_bars_n3.glb`](models/anti_roll_bars/anti_roll_bars_n3.glb) | 452 | 65 cm × 20 cm × 27 cm | 37,0 KB |
| <img src="previews/anti_roll_bars/anti_roll_bars_n4.png" width="110" alt="Barras tubulares com buchas de competição, peça de carro low poly (barras estabilizadoras, nível rali)"> | Rali<br>`n4` | **Barras tubulares com buchas de competição**<br>[`anti_roll_bars_n4.glb`](models/anti_roll_bars/anti_roll_bars_n4.glb) | 452 | 65 cm × 20 cm × 27 cm | 33,3 KB |
| <img src="previews/anti_roll_bars/anti_roll_bars_n5.png" width="110" alt="Barras de regulagem rápida, peça de carro low poly (barras estabilizadoras, nível preparação total)"> | Preparação total<br>`n5` | **Barras de regulagem rápida**<br>[`anti_roll_bars_n5.glb`](models/anti_roll_bars/anti_roll_bars_n5.glb) | 516 | 68 cm × 20 cm × 27 cm | 37,0 KB |

### Protetor de cárter

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/skid_plate/skid_plate_stock.png" width="110" alt="Protetor de cárter de fábrica, peça de carro low poly (protetor de cárter, nível de fábrica)"> | De fábrica<br>`stock` | **Protetor de cárter de fábrica**<br>[`skid_plate_stock.glb`](models/skid_plate/skid_plate_stock.glb) | 180 | 70 cm × 16 cm × 83 cm | 17,7 KB |
| <img src="previews/skid_plate/skid_plate_n1.png" width="110" alt="Protetor de aço, peça de carro low poly (protetor de cárter, nível rua)"> | Rua<br>`n1` | **Protetor de aço**<br>[`skid_plate_n1.glb`](models/skid_plate/skid_plate_n1.glb) | 244 | 70 cm × 16 cm × 83 cm | 21,3 KB |
| <img src="previews/skid_plate/skid_plate_n2.png" width="110" alt="Protetor de aço grosso, peça de carro low poly (protetor de cárter, nível esportivo)"> | Esportivo<br>`n2` | **Protetor de aço grosso**<br>[`skid_plate_n2.glb`](models/skid_plate/skid_plate_n2.glb) | 244 | 70 cm × 16 cm × 83 cm | 21,3 KB |
| <img src="previews/skid_plate/skid_plate_n3.png" width="110" alt="Protetor de alumínio, peça de carro low poly (protetor de cárter, nível competição)"> | Competição<br>`n3` | **Protetor de alumínio**<br>[`skid_plate_n3.glb`](models/skid_plate/skid_plate_n3.glb) | 308 | 70 cm × 16 cm × 83 cm | 26,1 KB |
| <img src="previews/skid_plate/skid_plate_n4.png" width="110" alt="Protetor de alumínio grosso, peça de carro low poly (protetor de cárter, nível rali)"> | Rali<br>`n4` | **Protetor de alumínio grosso**<br>[`skid_plate_n4.glb`](models/skid_plate/skid_plate_n4.glb) | 332 | 70 cm × 16 cm × 83 cm | 28,1 KB |
| <img src="previews/skid_plate/skid_plate_n5.png" width="110" alt="Protetor de compósito, peça de carro low poly (protetor de cárter, nível preparação total)"> | Preparação total<br>`n5` | **Protetor de compósito**<br>[`skid_plate_n5.glb`](models/skid_plate/skid_plate_n5.glb) | 396 | 70 cm × 16 cm × 83 cm | 33,5 KB |

### Gaiola de segurança

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/roll_cage/roll_cage_stock.png" width="110" alt="Gaiola de segurança de fábrica, peça de carro low poly (gaiola de segurança, nível de fábrica)"> | De fábrica<br>`stock` | **Gaiola de segurança de fábrica**<br>[`roll_cage_stock.glb`](models/roll_cage/roll_cage_stock.glb) | 68 | 1,26 m × 1,08 m × 19 cm | 13,2 KB |
| <img src="previews/roll_cage/roll_cage_n1.png" width="110" alt="Santo-antônio parafusado, peça de carro low poly (gaiola de segurança, nível rua)"> | Rua<br>`n1` | **Santo-antônio parafusado**<br>[`roll_cage_n1.glb`](models/roll_cage/roll_cage_n1.glb) | 564 | 1,30 m × 1,08 m × 1,00 m | 41,6 KB |
| <img src="previews/roll_cage/roll_cage_n2.png" width="110" alt="Gaiola parafusada de 4 pontos, peça de carro low poly (gaiola de segurança, nível esportivo)"> | Esportivo<br>`n2` | **Gaiola parafusada de 4 pontos**<br>[`roll_cage_n2.glb`](models/roll_cage/roll_cage_n2.glb) | 584 | 1,30 m × 1,08 m × 1,00 m | 43,1 KB |
| <img src="previews/roll_cage/roll_cage_n3.png" width="110" alt="Gaiola parafusada de 6 pontos, peça de carro low poly (gaiola de segurança, nível competição)"> | Competição<br>`n3` | **Gaiola parafusada de 6 pontos**<br>[`roll_cage_n3.glb`](models/roll_cage/roll_cage_n3.glb) | 908 | 1,30 m × 1,09 m × 2,30 m | 65,2 KB |
| <img src="previews/roll_cage/roll_cage_n4.png" width="110" alt="Gaiola soldada multiponto, peça de carro low poly (gaiola de segurança, nível rali)"> | Rali<br>`n4` | **Gaiola soldada multiponto**<br>[`roll_cage_n4.glb`](models/roll_cage/roll_cage_n4.glb) | 452 | 1,30 m × 1,09 m × 2,30 m | 35,4 KB |
| <img src="previews/roll_cage/roll_cage_n5.png" width="110" alt="Gaiola integrada de cromo-molibdênio, peça de carro low poly (gaiola de segurança, nível preparação total)"> | Preparação total<br>`n5` | **Gaiola integrada de cromo-molibdênio**<br>[`roll_cage_n5.glb`](models/roll_cage/roll_cage_n5.glb) | 596 | 1,30 m × 1,09 m × 2,30 m | 44,2 KB |

### Alívio de peso

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/weight_reduction_kit/weight_reduction_kit_stock.png" width="110" alt="Alívio de peso de fábrica, peça de carro low poly (alívio de peso, nível de fábrica)"> | De fábrica<br>`stock` | **Alívio de peso de fábrica**<br>[`weight_reduction_kit_stock.glb`](models/weight_reduction_kit/weight_reduction_kit_stock.glb) | 148 | 1,00 m × 97 cm × 73 cm | 15,1 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_n1.png" width="110" alt="Sem acabamento interno, peça de carro low poly (alívio de peso, nível rua)"> | Rua<br>`n1` | **Sem acabamento interno**<br>[`weight_reduction_kit_n1.glb`](models/weight_reduction_kit/weight_reduction_kit_n1.glb) | 136 | 1,00 m × 97 cm × 73 cm | 14,0 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_n2.png" width="110" alt="Sem banco traseiro e forrações, peça de carro low poly (alívio de peso, nível esportivo)"> | Esportivo<br>`n2` | **Sem banco traseiro e forrações**<br>[`weight_reduction_kit_n2.glb`](models/weight_reduction_kit/weight_reduction_kit_n2.glb) | 144 | 1,00 m × 97 cm × 73 cm | 14,7 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_n3.png" width="110" alt="Painéis em fibra, peça de carro low poly (alívio de peso, nível competição)"> | Competição<br>`n3` | **Painéis em fibra**<br>[`weight_reduction_kit_n3.glb`](models/weight_reduction_kit/weight_reduction_kit_n3.glb) | 204 | 1,00 m × 97 cm × 73 cm | 20,6 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_n4.png" width="110" alt="Vidros de policarbonato, peça de carro low poly (alívio de peso, nível rali)"> | Rali<br>`n4` | **Vidros de policarbonato**<br>[`weight_reduction_kit_n4.glb`](models/weight_reduction_kit/weight_reduction_kit_n4.glb) | 272 | 1,00 m × 97 cm × 73 cm | 25,4 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_n5.png" width="110" alt="Carroceria aliviada completa, peça de carro low poly (alívio de peso, nível preparação total)"> | Preparação total<br>`n5` | **Carroceria aliviada completa**<br>[`weight_reduction_kit_n5.glb`](models/weight_reduction_kit/weight_reduction_kit_n5.glb) | 412 | 1,00 m × 97 cm × 73 cm | 34,8 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_special.png" width="110" alt="Alívio com reforço nos pontos certos (prêmio), peça de carro low poly (alívio de peso, nível especial)"> | Especial<br>`special` | **Alívio com reforço nos pontos certos (prêmio)**<br>[`weight_reduction_kit_special.glb`](models/weight_reduction_kit/weight_reduction_kit_special.glb) | 412 | 1,00 m × 97 cm × 73 cm | 34,8 KB |

## Freios

![Mosaico das peças de freios em todos os níveis](docs/brakes.jpg)

### Pastilhas de freio

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/brake_pads/brake_pads_stock.png" width="110" alt="Pastilhas de freio de fábrica, peça de carro low poly (pastilhas de freio, nível de fábrica)"> | De fábrica<br>`stock` | **Pastilhas de freio de fábrica**<br>[`brake_pads_stock.glb`](models/brake_pads/brake_pads_stock.glb) | 128 | 19 cm × 6 cm × 9 cm | 14,2 KB |
| <img src="previews/brake_pads/brake_pads_n1.png" width="110" alt="Pastilhas de alto atrito, peça de carro low poly (pastilhas de freio, nível rua)"> | Rua<br>`n1` | **Pastilhas de alto atrito**<br>[`brake_pads_n1.glb`](models/brake_pads/brake_pads_n1.glb) | 128 | 19 cm × 6 cm × 9 cm | 14,2 KB |
| <img src="previews/brake_pads/brake_pads_n2.png" width="110" alt="Pastilhas esportivas, peça de carro low poly (pastilhas de freio, nível esportivo)"> | Esportivo<br>`n2` | **Pastilhas esportivas**<br>[`brake_pads_n2.glb`](models/brake_pads/brake_pads_n2.glb) | 128 | 19 cm × 6 cm × 10 cm | 14,2 KB |
| <img src="previews/brake_pads/brake_pads_n3.png" width="110" alt="Pastilhas de competição, peça de carro low poly (pastilhas de freio, nível competição)"> | Competição<br>`n3` | **Pastilhas de competição**<br>[`brake_pads_n3.glb`](models/brake_pads/brake_pads_n3.glb) | 152 | 19 cm × 6 cm × 10 cm | 17,3 KB |
| <img src="previews/brake_pads/brake_pads_n4.png" width="110" alt="Pastilhas de competição para terra, peça de carro low poly (pastilhas de freio, nível rali)"> | Rali<br>`n4` | **Pastilhas de competição para terra**<br>[`brake_pads_n4.glb`](models/brake_pads/brake_pads_n4.glb) | 200 | 19 cm × 6 cm × 11 cm | 21,4 KB |
| <img src="previews/brake_pads/brake_pads_n5.png" width="110" alt="Pastilhas de rali (mordem a frio), peça de carro low poly (pastilhas de freio, nível preparação total)"> | Preparação total<br>`n5` | **Pastilhas de rali (mordem a frio)**<br>[`brake_pads_n5.glb`](models/brake_pads/brake_pads_n5.glb) | 172 | 24 cm × 13 cm × 11 cm | 18,9 KB |

### Discos e pinças

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/brake_discs_calipers/brake_discs_calipers_stock.png" width="110" alt="Discos e pinças de fábrica, peça de carro low poly (discos e pinças, nível de fábrica)"> | De fábrica<br>`stock` | **Discos e pinças de fábrica**<br>[`brake_discs_calipers_stock.glb`](models/brake_discs_calipers/brake_discs_calipers_stock.glb) | 336 | 9 cm × 28 cm × 26 cm | 23,7 KB |
| <img src="previews/brake_discs_calipers/brake_discs_calipers_n1.png" width="110" alt="Discos ranhurados, peça de carro low poly (discos e pinças, nível rua)"> | Rua<br>`n1` | **Discos ranhurados**<br>[`brake_discs_calipers_n1.glb`](models/brake_discs_calipers/brake_discs_calipers_n1.glb) | 408 | 9 cm × 30 cm × 28 cm | 29,7 KB |
| <img src="previews/brake_discs_calipers/brake_discs_calipers_n2.png" width="110" alt="Discos ventilados maiores, peça de carro low poly (discos e pinças, nível esportivo)"> | Esportivo<br>`n2` | **Discos ventilados maiores**<br>[`brake_discs_calipers_n2.glb`](models/brake_discs_calipers/brake_discs_calipers_n2.glb) | 568 | 11 cm × 32 cm × 30 cm | 37,7 KB |
| <img src="previews/brake_discs_calipers/brake_discs_calipers_n3.png" width="110" alt="Discos ventilados com pinça de 4 pistões, peça de carro low poly (discos e pinças, nível competição)"> | Competição<br>`n3` | **Discos ventilados com pinça de 4 pistões**<br>[`brake_discs_calipers_n3.glb`](models/brake_discs_calipers/brake_discs_calipers_n3.glb) | 604 | 11 cm × 35 cm × 33 cm | 41,4 KB |
| <img src="previews/brake_discs_calipers/brake_discs_calipers_n4.png" width="110" alt="Discos flutuantes com pinça de 4 pistões, peça de carro low poly (discos e pinças, nível rali)"> | Rali<br>`n4` | **Discos flutuantes com pinça de 4 pistões**<br>[`brake_discs_calipers_n4.glb`](models/brake_discs_calipers/brake_discs_calipers_n4.glb) | 844 | 11 cm × 38 cm × 35 cm | 57,7 KB |
| <img src="previews/brake_discs_calipers/brake_discs_calipers_n5.png" width="110" alt="Discos flutuantes com pinça de 6 pistões, peça de carro low poly (discos e pinças, nível preparação total)"> | Preparação total<br>`n5` | **Discos flutuantes com pinça de 6 pistões**<br>[`brake_discs_calipers_n5.glb`](models/brake_discs_calipers/brake_discs_calipers_n5.glb) | 844 | 11 cm × 41 cm × 38 cm | 57,7 KB |

### Balanço de freio

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/brake_bias/brake_bias_stock.png" width="110" alt="Balanço de freio de fábrica, peça de carro low poly (balanço de freio, nível de fábrica)"> | De fábrica<br>`stock` | **Balanço de freio de fábrica**<br>[`brake_bias_stock.glb`](models/brake_bias/brake_bias_stock.glb) | 96 | 30 cm × 7 cm × 20 cm | 11,7 KB |
| <img src="previews/brake_bias/brake_bias_n1.png" width="110" alt="Válvula reguladora no assoalho, peça de carro low poly (balanço de freio, nível rua)"> | Rua<br>`n1` | **Válvula reguladora no assoalho**<br>[`brake_bias_n1.glb`](models/brake_bias/brake_bias_n1.glb) | 136 | 30 cm × 7 cm × 20 cm | 13,9 KB |
| <img src="previews/brake_bias/brake_bias_n2.png" width="110" alt="Válvula reguladora no painel, peça de carro low poly (balanço de freio, nível esportivo)"> | Esportivo<br>`n2` | **Válvula reguladora no painel**<br>[`brake_bias_n2.glb`](models/brake_bias/brake_bias_n2.glb) | 142 | 23 cm × 12 cm × 22 cm | 12,8 KB |
| <img src="previews/brake_bias/brake_bias_n3.png" width="110" alt="Pedaleira com barra de balanço, peça de carro low poly (balanço de freio, nível competição)"> | Competição<br>`n3` | **Pedaleira com barra de balanço**<br>[`brake_bias_n3.glb`](models/brake_bias/brake_bias_n3.glb) | 260 | 34 cm × 34 cm × 33 cm | 22,0 KB |
| <img src="previews/brake_bias/brake_bias_n4.png" width="110" alt="Pedaleira de competição, peça de carro low poly (balanço de freio, nível rali)"> | Rali<br>`n4` | **Pedaleira de competição**<br>[`brake_bias_n4.glb`](models/brake_bias/brake_bias_n4.glb) | 260 | 34 cm × 34 cm × 33 cm | 22,0 KB |
| <img src="previews/brake_bias/brake_bias_n5.png" width="110" alt="Pedaleira de competição com regulagem no painel, peça de carro low poly (balanço de freio, nível preparação total)"> | Preparação total<br>`n5` | **Pedaleira de competição com regulagem no painel**<br>[`brake_bias_n5.glb`](models/brake_bias/brake_bias_n5.glb) | 332 | 43 cm × 38 cm × 37 cm | 28,2 KB |

### Freio de mão

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/handbrake/handbrake_stock.png" width="110" alt="Freio de mão de fábrica, peça de carro low poly (freio de mão, nível de fábrica)"> | De fábrica<br>`stock` | **Freio de mão de fábrica**<br>[`handbrake_stock.glb`](models/handbrake/handbrake_stock.glb) | 184 | 13 cm × 17 cm × 78 cm | 19,0 KB |
| <img src="previews/handbrake/handbrake_n1.png" width="110" alt="Freio de mão reforçado, peça de carro low poly (freio de mão, nível rua)"> | Rua<br>`n1` | **Freio de mão reforçado**<br>[`handbrake_n1.glb`](models/handbrake/handbrake_n1.glb) | 184 | 13 cm × 17 cm × 78 cm | 18,9 KB |
| <img src="previews/handbrake/handbrake_n2.png" width="110" alt="Freio de mão com cabo de competição, peça de carro low poly (freio de mão, nível esportivo)"> | Esportivo<br>`n2` | **Freio de mão com cabo de competição**<br>[`handbrake_n2.glb`](models/handbrake/handbrake_n2.glb) | 184 | 13 cm × 17 cm × 78 cm | 18,9 KB |
| <img src="previews/handbrake/handbrake_n3.png" width="110" alt="Freio de mão hidráulico (alavanca vertical), peça de carro low poly (freio de mão, nível competição)"> | Competição<br>`n3` | **Freio de mão hidráulico (alavanca vertical)**<br>[`handbrake_n3.glb`](models/handbrake/handbrake_n3.glb) | 242 | 20 cm × 46 cm × 52 cm | 19,6 KB |
| <img src="previews/handbrake/handbrake_n4.png" width="110" alt="Freio de mão hidráulico de competição, peça de carro low poly (freio de mão, nível rali)"> | Rali<br>`n4` | **Freio de mão hidráulico de competição**<br>[`handbrake_n4.glb`](models/handbrake/handbrake_n4.glb) | 274 | 20 cm × 50 cm × 52 cm | 21,4 KB |
| <img src="previews/handbrake/handbrake_n5.png" width="110" alt="Hidráulico com desacoplamento do diferencial central, peça de carro low poly (freio de mão, nível preparação total)"> | Preparação total<br>`n5` | **Hidráulico com desacoplamento do diferencial central**<br>[`handbrake_n5.glb`](models/handbrake/handbrake_n5.glb) | 326 | 20 cm × 56 cm × 53 cm | 24,8 KB |

## Carroceria e aerodinâmica

![Mosaico das peças de carroceria e aerodinâmica em todos os níveis](docs/bodywork-and-aerodynamics.jpg)

### Aerofólio traseiro

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/rear_wing/rear_wing_stock.png" width="110" alt="Aerofólio traseiro de fábrica, peça de carro low poly (aerofólio traseiro, nível de fábrica)"> | De fábrica<br>`stock` | **Aerofólio traseiro de fábrica**<br>[`rear_wing_stock.glb`](models/rear_wing/rear_wing_stock.glb) | 24 | 1,00 m × 9 cm × 32 cm | 6,1 KB |
| <img src="previews/rear_wing/rear_wing_n1.png" width="110" alt="Aerofólio de teto, peça de carro low poly (aerofólio traseiro, nível rua)"> | Rua<br>`n1` | **Aerofólio de teto**<br>[`rear_wing_n1.glb`](models/rear_wing/rear_wing_n1.glb) | 48 | 1,05 m × 12 cm × 39 cm | 10,9 KB |
| <img src="previews/rear_wing/rear_wing_n2.png" width="110" alt="Aerofólio de teto ampliado, peça de carro low poly (aerofólio traseiro, nível esportivo)"> | Esportivo<br>`n2` | **Aerofólio de teto ampliado**<br>[`rear_wing_n2.glb`](models/rear_wing/rear_wing_n2.glb) | 72 | 1,15 m × 15 cm × 43 cm | 12,9 KB |
| <img src="previews/rear_wing/rear_wing_n3.png" width="110" alt="Aerofólio regulável, peça de carro low poly (aerofólio traseiro, nível competição)"> | Competição<br>`n3` | **Aerofólio regulável**<br>[`rear_wing_n3.glb`](models/rear_wing/rear_wing_n3.glb) | 208 | 1,21 m × 30 cm × 32 cm | 20,6 KB |
| <img src="previews/rear_wing/rear_wing_n4.png" width="110" alt="Aerofólio de competição, peça de carro low poly (aerofólio traseiro, nível rali)"> | Rali<br>`n4` | **Aerofólio de competição**<br>[`rear_wing_n4.glb`](models/rear_wing/rear_wing_n4.glb) | 100 | 1,31 m × 34 cm × 36 cm | 14,0 KB |
| <img src="previews/rear_wing/rear_wing_n5.png" width="110" alt="Aerofólio de competição em carbono, peça de carro low poly (aerofólio traseiro, nível preparação total)"> | Preparação total<br>`n5` | **Aerofólio de competição em carbono**<br>[`rear_wing_n5.glb`](models/rear_wing/rear_wing_n5.glb) | 100 | 1,37 m × 38 cm × 38 cm | 14,0 KB |

### Para-choque dianteiro

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/front_bumper/front_bumper_stock.png" width="110" alt="Para-choque dianteiro de fábrica, peça de carro low poly (para-choque dianteiro, nível de fábrica)"> | De fábrica<br>`stock` | **Para-choque dianteiro de fábrica**<br>[`front_bumper_stock.glb`](models/front_bumper/front_bumper_stock.glb) | 56 | 1,60 m × 42 cm × 18 cm | 8,5 KB |
| <img src="previews/front_bumper/front_bumper_n1.png" width="110" alt="Para-choque esportivo, peça de carro low poly (para-choque dianteiro, nível rua)"> | Rua<br>`n1` | **Para-choque esportivo**<br>[`front_bumper_n1.glb`](models/front_bumper/front_bumper_n1.glb) | 68 | 1,60 m × 42 cm × 20 cm | 9,5 KB |
| <img src="previews/front_bumper/front_bumper_n2.png" width="110" alt="Para-choque com defletor, peça de carro low poly (para-choque dianteiro, nível esportivo)"> | Esportivo<br>`n2` | **Para-choque com defletor**<br>[`front_bumper_n2.glb`](models/front_bumper/front_bumper_n2.glb) | 104 | 1,60 m × 43 cm × 29 cm | 12,5 KB |
| <img src="previews/front_bumper/front_bumper_n3.png" width="110" alt="Para-choque com defletor e reforço, peça de carro low poly (para-choque dianteiro, nível competição)"> | Competição<br>`n3` | **Para-choque com defletor e reforço**<br>[`front_bumper_n3.glb`](models/front_bumper/front_bumper_n3.glb) | 160 | 1,60 m × 43 cm × 36 cm | 17,9 KB |
| <img src="previews/front_bumper/front_bumper_n4.png" width="110" alt="Para-choque de rali reforçado, peça de carro low poly (para-choque dianteiro, nível rali)"> | Rali<br>`n4` | **Para-choque de rali reforçado**<br>[`front_bumper_n4.glb`](models/front_bumper/front_bumper_n4.glb) | 196 | 1,60 m × 45 cm × 36 cm | 22,7 KB |
| <img src="previews/front_bumper/front_bumper_n5.png" width="110" alt="Para-choque de rali em fibra com reforço, peça de carro low poly (para-choque dianteiro, nível preparação total)"> | Preparação total<br>`n5` | **Para-choque de rali em fibra com reforço**<br>[`front_bumper_n5.glb`](models/front_bumper/front_bumper_n5.glb) | 208 | 1,60 m × 45 cm × 36 cm | 23,7 KB |

### Faróis auxiliares

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/auxiliary_lights/auxiliary_lights_stock.png" width="110" alt="Faróis auxiliares de fábrica, peça de carro low poly (faróis auxiliares, nível de fábrica)"> | De fábrica<br>`stock` | **Faróis auxiliares de fábrica**<br>[`auxiliary_lights_stock.glb`](models/auxiliary_lights/auxiliary_lights_stock.glb) | 60 | 80 cm × 16 cm × 9 cm | 11,9 KB |
| <img src="previews/auxiliary_lights/auxiliary_lights_n1.png" width="110" alt="Dois faróis de milha, peça de carro low poly (faróis auxiliares, nível rua)"> | Rua<br>`n1` | **Dois faróis de milha**<br>[`auxiliary_lights_n1.glb`](models/auxiliary_lights/auxiliary_lights_n1.glb) | 304 | 72 cm × 20 cm × 13 cm | 23,9 KB |
| <img src="previews/auxiliary_lights/auxiliary_lights_n2.png" width="110" alt="Quatro faróis de milha, peça de carro low poly (faróis auxiliares, nível esportivo)"> | Esportivo<br>`n2` | **Quatro faróis de milha**<br>[`auxiliary_lights_n2.glb`](models/auxiliary_lights/auxiliary_lights_n2.glb) | 636 | 72 cm × 17 cm × 13 cm | 43,5 KB |
| <img src="previews/auxiliary_lights/auxiliary_lights_n3.png" width="110" alt="Barra com quatro faróis de longo alcance, peça de carro low poly (faróis auxiliares, nível competição)"> | Competição<br>`n3` | **Barra com quatro faróis de longo alcance**<br>[`auxiliary_lights_n3.glb`](models/auxiliary_lights/auxiliary_lights_n3.glb) | 612 | 1,22 m × 31 cm × 14 cm | 40,9 KB |
| <img src="previews/auxiliary_lights/auxiliary_lights_n4.png" width="110" alt="Barra de faróis de rali, peça de carro low poly (faróis auxiliares, nível rali)"> | Rali<br>`n4` | **Barra de faróis de rali**<br>[`auxiliary_lights_n4.glb`](models/auxiliary_lights/auxiliary_lights_n4.glb) | 704 | 1,22 m × 33 cm × 16 cm | 48,7 KB |
| <img src="previews/auxiliary_lights/auxiliary_lights_n5.png" width="110" alt="Barra de LED de rali, peça de carro low poly (faróis auxiliares, nível preparação total)"> | Preparação total<br>`n5` | **Barra de LED de rali**<br>[`auxiliary_lights_n5.glb`](models/auxiliary_lights/auxiliary_lights_n5.glb) | 224 | 1,24 m × 19 cm × 8 cm | 27,0 KB |

### Para-barros

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/mud_flaps/mud_flaps_stock.png" width="110" alt="Para-barros de fábrica, peça de carro low poly (para-barros, nível de fábrica)"> | De fábrica<br>`stock` | **Para-barros de fábrica**<br>[`mud_flaps_stock.glb`](models/mud_flaps/mud_flaps_stock.glb) | 60 | 26 cm × 16 cm × 1 cm | 12,0 KB |
| <img src="previews/mud_flaps/mud_flaps_n1.png" width="110" alt="Para-barros de borracha, peça de carro low poly (para-barros, nível rua)"> | Rua<br>`n1` | **Para-barros de borracha**<br>[`mud_flaps_n1.glb`](models/mud_flaps/mud_flaps_n1.glb) | 60 | 30 cm × 24 cm × 1 cm | 12,0 KB |
| <img src="previews/mud_flaps/mud_flaps_n2.png" width="110" alt="Para-barros de rali, peça de carro low poly (para-barros, nível esportivo)"> | Esportivo<br>`n2` | **Para-barros de rali**<br>[`mud_flaps_n2.glb`](models/mud_flaps/mud_flaps_n2.glb) | 72 | 34 cm × 36 cm × 1 cm | 13,1 KB |
| <img src="previews/mud_flaps/mud_flaps_n3.png" width="110" alt="Para-barros de rali reforçados, peça de carro low poly (para-barros, nível competição)"> | Competição<br>`n3` | **Para-barros de rali reforçados**<br>[`mud_flaps_n3.glb`](models/mud_flaps/mud_flaps_n3.glb) | 124 | 35 cm × 46 cm × 14 cm | 18,0 KB |
| <img src="previews/mud_flaps/mud_flaps_n4.png" width="110" alt="Para-barros de poliuretano, peça de carro low poly (para-barros, nível rali)"> | Rali<br>`n4` | **Para-barros de poliuretano**<br>[`mud_flaps_n4.glb`](models/mud_flaps/mud_flaps_n4.glb) | 124 | 37 cm × 48 cm × 14 cm | 18,0 KB |
| <img src="previews/mud_flaps/mud_flaps_n5.png" width="110" alt="Para-barros de poliuretano de competição, peça de carro low poly (para-barros, nível preparação total)"> | Preparação total<br>`n5` | **Para-barros de poliuretano de competição**<br>[`mud_flaps_n5.glb`](models/mud_flaps/mud_flaps_n5.glb) | 148 | 39 cm × 50 cm × 14 cm | 20,0 KB |

## Conversões

![Mosaico das peças de conversões em todos os níveis](docs/conversions.jpg)

### Conversão para tração integral

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_stock.png" width="110" alt="Conversão para tração integral de fábrica, peça de carro low poly (conversão para tração integral, nível de fábrica)"> | De fábrica<br>`stock` | **Conversão para tração integral de fábrica**<br>[`all_wheel_drive_conversion_stock.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_stock.glb) | 172 | 76 cm × 24 cm × 26 cm | 13,8 KB |
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_n1.png" width="110" alt="Tração integral com acoplamento viscoso (pesada), peça de carro low poly (conversão para tração integral, nível rua)"> | Rua<br>`n1` | **Tração integral com acoplamento viscoso (pesada)**<br>[`all_wheel_drive_conversion_n1.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_n1.glb) | 436 | 60 cm × 26 cm × 1,51 m | 27,3 KB |
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_n2.png" width="110" alt="Tração integral com central viscoso, peça de carro low poly (conversão para tração integral, nível esportivo)"> | Esportivo<br>`n2` | **Tração integral com central viscoso**<br>[`all_wheel_drive_conversion_n2.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_n2.glb) | 388 | 60 cm × 26 cm × 1,51 m | 24,7 KB |
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_n3.png" width="110" alt="Tração integral com central viscoso aliviada, peça de carro low poly (conversão para tração integral, nível competição)"> | Competição<br>`n3` | **Tração integral com central viscoso aliviada**<br>[`all_wheel_drive_conversion_n3.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_n3.glb) | 388 | 60 cm × 26 cm × 1,51 m | 25,8 KB |
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_n4.png" width="110" alt="Tração integral com central mecânico, peça de carro low poly (conversão para tração integral, nível rali)"> | Rali<br>`n4` | **Tração integral com central mecânico**<br>[`all_wheel_drive_conversion_n4.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_n4.glb) | 424 | 60 cm × 26 cm × 1,51 m | 28,8 KB |
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_n5.png" width="110" alt="Tração integral de competição com central mecânico, peça de carro low poly (conversão para tração integral, nível preparação total)"> | Preparação total<br>`n5` | **Tração integral de competição com central mecânico**<br>[`all_wheel_drive_conversion_n5.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_n5.glb) | 424 | 60 cm × 26 cm × 1,51 m | 28,8 KB |

### Monobloco reforçado

| Prévia | Nível | Peça | Triângulos | Medidas (L × A × P) | Tamanho |
|---|---|---|---|---|---|
| <img src="previews/seam_welded_shell/seam_welded_shell_stock.png" width="110" alt="Monobloco reforçado de fábrica, peça de carro low poly (monobloco reforçado, nível de fábrica)"> | De fábrica<br>`stock` | **Monobloco reforçado de fábrica**<br>[`seam_welded_shell_stock.glb`](models/seam_welded_shell/seam_welded_shell_stock.glb) | 192 | 1,22 m × 40 cm × 1,01 m | 15,5 KB |
| <img src="previews/seam_welded_shell/seam_welded_shell_n1.png" width="110" alt="Pontos de fixação soldados, peça de carro low poly (monobloco reforçado, nível rua)"> | Rua<br>`n1` | **Pontos de fixação soldados**<br>[`seam_welded_shell_n1.glb`](models/seam_welded_shell/seam_welded_shell_n1.glb) | 480 | 1,22 m × 40 cm × 1,01 m | 35,0 KB |
| <img src="previews/seam_welded_shell/seam_welded_shell_n2.png" width="110" alt="Monobloco com reforços soldados, peça de carro low poly (monobloco reforçado, nível esportivo)"> | Esportivo<br>`n2` | **Monobloco com reforços soldados**<br>[`seam_welded_shell_n2.glb`](models/seam_welded_shell/seam_welded_shell_n2.glb) | 600 | 1,22 m × 40 cm × 1,01 m | 43,5 KB |
| <img src="previews/seam_welded_shell/seam_welded_shell_n3.png" width="110" alt="Monobloco costurado nas torres, peça de carro low poly (monobloco reforçado, nível competição)"> | Competição<br>`n3` | **Monobloco costurado nas torres**<br>[`seam_welded_shell_n3.glb`](models/seam_welded_shell/seam_welded_shell_n3.glb) | 836 | 1,22 m × 40 cm × 1,01 m | 62,7 KB |
| <img src="previews/seam_welded_shell/seam_welded_shell_n4.png" width="110" alt="Monobloco de competição, peça de carro low poly (monobloco reforçado, nível rali)"> | Rali<br>`n4` | **Monobloco de competição**<br>[`seam_welded_shell_n4.glb`](models/seam_welded_shell/seam_welded_shell_n4.glb) | 888 | 1,22 m × 40 cm × 1,01 m | 66,3 KB |
| <img src="previews/seam_welded_shell/seam_welded_shell_n5.png" width="110" alt="Monobloco de competição costurado, peça de carro low poly (monobloco reforçado, nível preparação total)"> | Preparação total<br>`n5` | **Monobloco de competição costurado**<br>[`seam_welded_shell_n5.glb`](models/seam_welded_shell/seam_welded_shell_n5.glb) | 1.024 | 1,22 m × 40 cm × 1,01 m | 75,8 KB |

## Pastas

- `models/<tipo>/<tipo>_<nível>.glb`: uma peça num nível (`stock`, `n1` a `n5`, `special`).
- `textures/`: as 4 texturas de 64 × 64 px (`carbon.png`, `metal.png`, `plastic.png`, `rubber.png`), as mesmas que vão dentro dos `.glb`.
- `previews/<tipo>/<tipo>_<nível>.png`: vista três-quartos de cada arquivo.
- `catalog.json`: seções, tipos, níveis, nomes, medidas, triângulos, materiais e caminhos dos arquivos.
- `docs/`: capa, mosaico geral e um mosaico por seção.

## Perguntas frequentes

### Em que formato estão as peças?

Em glTF 2.0 binário (`.glb`), um arquivo por peça e por nível, com malha, materiais e texturas embutidos. As texturas também estão soltas em PNG.

### Que motores de jogo e programas 3D abrem os arquivos?

Qualquer motor de jogo, biblioteca web 3D ou editor 3D que leia glTF 2.0. Não há extensões proprietárias: só malha, cor por vértice, materiais simples e texturas PNG.

### Posso usar num jogo comercial?

Sim. As peças estão em domínio público (CC0 1.0): use, modifique e redistribua, inclusive em projetos comerciais, sem pedir licença nem dar crédito. O crédito é bem-vindo (veja [`CITATION.cff`](CITATION.cff)).

### Para que servem os níveis?

Cada peça aparece em todas as etapas de uma árvore de preparação, do original de fábrica à preparação total de rali: um menu de oficina, loja ou melhoria mostra a peça que o jogador vai comprar e troca no lugar.

### As peças funcionam de verdade?

São modelos para ver, não peças de engenharia: a forma lembra a peça real (turbina com caracol, gaiola com tubos, disco ventilado com pinça), mas as medidas são de jogo.

### Como foram feitas?

Por script: cada peça é montada por código a partir de cilindros, caixas chanfradas e tubos e exportada em glTF. Cada nível foi separado num arquivo, aberto de novo e desenhado para conferir a prévia.

## Outros pacotes CC0 gratuitos do mesmo autor

- [Rally Cars Low Poly 3D Models](https://kkyqr.itch.io/rally-cars-low-poly-3d-models)
- [Car Wheels & Tires Low Poly 3D Models](https://kkyqr.itch.io/car-wheels-tires-low-poly-3d-models)
- [Low Poly Characters: Rigged & Animated 3D People](https://kkyqr.itch.io/low-poly-characters-rigged-animated)
- [Race Track & Street Props Low Poly 3D](https://kkyqr.itch.io/race-track-street-props-low-poly-3d)
- [Retro Town Buildings Low Poly 3D](https://kkyqr.itch.io/retro-town-buildings-low-poly-3d)
- [Nature & Countryside Low Poly 3D Models](https://kkyqr.itch.io/nature-countryside-low-poly-3d-models)
- [Brazil Landmarks Low Poly 3D Models](https://kkyqr.itch.io/brazil-landmarks-low-poly-3d-models)
- [Agribusiness & Agriculture 3D Props](https://kkyqr.itch.io/agribusiness-agriculture-3d-props)

## Licença

Domínio público ([CC0 1.0](LICENSE)): use, modifique e redistribua, inclusive em projetos comerciais, sem pedir licença nem dar crédito. O crédito a Kayque Rotondo é bem-vindo; os metadados de citação estão em [`CITATION.cff`](CITATION.cff).
