# Projeto IP-SP — Eficiência Energética em Iluminação Pública (SP)

Notebooks Python para Google Colab que implementam o pipeline completo do artigo
"Energy Efficiency and Urbanization: An Exploratory Analysis of Public Lighting and
Demographic Data from Municipalities in the State of São Paulo".

## Estrutura esperada no Google Drive

Crie esta pasta antes de rodar (você pode usar qualquer caminho — basta editar
`DRIVE_BASE` na 2ª célula de cada notebook):

```
/content/drive/MyDrive/IP_SP/
├── data/
│   ├── raw/                    # ⇐ colocar aqui os xlsx originais
│   │   ├── Anuarios_Semil.xlsx
│   │   ├── Censo_Iluminacao_SP_2022.xlsx
│   │   ├── Areas_Por_Recorte_Territorial_2019.xlsx
│   │   ├── Comparacao_2015_2019.xlsx
│   │   ├── MAPBIOMAS_BRAZIL-COVERAGE_STATISTICS-COL_10_1-MUNICIPALITIES_STATES_BIOMES.xlsx
│   │   ├── populacao_sp_2006_2025_longo.xlsx
│   │   ├── populacao_sp_2006_2025_largo.xlsx
│   │   ├── pib_municipios_sp_longo.xlsx
│   │   ├── pib_municipios_sp_largo.xlsx
│   │   └── geo/               # ⇐ shapefiles (todos os 5 arquivos de cada)
│   │       ├── SP_Municipios_2024.shp/.dbf/.prj/.shx/.cpg
│   │       └── AU_2022_AreasUrbanizadas2019_Brasil.shp/...
│   ├── interim/                 # parquets intermediários (auto)
│   └── processed/               # tabelas finalizadas (auto)
└── outputs/
    ├── figures/                 # PNG + PDF (auto)
    └── tables/                  # CSVs (auto)
```

## Ordem de execução

Execute os notebooks **na sequência** — cada um consome o que o anterior produziu.

| # | Notebook | Consome | Produz |
|---|----------|---------|--------|
| 01 | `01_ingestao_e_master.ipynb` | xlsx em `data/raw/` | `energia_long.parquet`, `area_urbana_mapbiomas.parquet`, `censo_ip_2022.parquet`, `master_panel.parquet` |
| 02 | `02_indicadores.ipynb` | `master_panel.parquet` (+ `areas_municipais` se disponível) | `master_features.parquet`, EDA |
| 03 | `03_promethee.ipynb` | `master_features.parquet` | `master_ranking.parquet`, sensibilidade, bootstrap |
| 04 | `04_espacial.ipynb` | `master_features.parquet` + shapefiles | `areas_municipais.parquet`, mapas, Moran, LISA |
| 05 | `05_visualizacoes_artigo.ipynb` | tudo acima | 8 figuras finalizadas (PNG+PDF) para o artigo |

> **Recomendação importante:** depois de rodar o **NB 04** pela primeira vez (ele
> calcula `area_total_km2` a partir do shapefile), volte ao **NB 02** e rode-o de
> novo — os indicadores `densidade_ip` e `razao_cons_urb` virão preenchidos, e
> o **NB 03** terá 6 critérios em vez de 4.

## Setup no Colab

A primeira célula de cada notebook é idempotente:

```python
# Monta o Drive (se ainda não montado) e instala pacotes (se faltarem)
# ... ensure(...)
```

Você pode executar a qualquer momento sem efeito colateral.

## Configuração do caminho

Cada notebook tem na 2ª célula:

```python
DRIVE_BASE = Path("/content/drive/MyDrive/IP_SP")
```

Mude esta única linha em **todos os 5 notebooks** se quiser usar outro diretório.

## Validação local (já feita)

Os notebooks 01, 02, 03 e 05 foram **executados end-to-end** com os dados reais e
produzem todos os artefatos esperados. O NB 04 requer os shapefiles
(`SP_Municipios_2024.shp` e auxiliares) — só então roda.

## Dúvidas frequentes

**P: A célula `ensure(...)` demora a primeira vez.**
R: Sim — instala geopandas, libpysal, esda e outros. ~3-5 min na primeira execução.

**P: O notebook 02 mostra `densidade_ip = NaN` em tudo.**
R: Esperado. Rode o NB 04 para gerar `areas_municipais.parquet` (a partir do
shapefile), depois reexecute o NB 02.

**P: Aparece `FileNotFoundError` no NB 04.**
R: Coloque os 5 arquivos do shapefile (.shp, .dbf, .prj, .shx, .cpg) em
`data/raw/geo/`. Os 5 são obrigatórios.

**P: Posso reordenar / pular notebooks?**
R: NB 01 → 02 → 03 é obrigatório nessa ordem. NB 04 e 05 podem rodar a qualquer
momento depois do NB 03.

## Saídas esperadas

Ao final dos 5 notebooks você terá:

- 6 arquivos `.parquet` (dados processados e indicadores)
- 8+ arquivos `.csv` (tabelas de auditoria, rankings, sensibilidade)
- 15-20 figuras `.png` + `.pdf` em qualidade de publicação (300 dpi)
