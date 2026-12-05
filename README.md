<!-- ═══════════════════════════════ HERO ═══════════════════════════════ -->
<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Ferramentas para Dados · Tratamento · Enriquecimento · Amostragem"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-0B0B0F?style=for-the-badge&logo=python&logoColor=E11D48" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-0B0B0F?style=for-the-badge&logo=pandas&logoColor=E11D48" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-0B0B0F?style=for-the-badge&logo=numpy&logoColor=E11D48" alt="NumPy">
  <img src="https://img.shields.io/badge/Scikit--Learn-0B0B0F?style=for-the-badge&logo=scikitlearn&logoColor=E11D48" alt="Scikit-Learn">
  <img src="https://img.shields.io/badge/Jupyter-0B0B0F?style=for-the-badge&logo=jupyter&logoColor=E11D48" alt="Jupyter">
</p>

<!-- ═══════════════════════════════ SOBRE ═══════════════════════════════ -->
## <img src="https://api.iconify.design/tabler/tools.svg?color=%23E11D48" height="24" align="top"/> Sobre &nbsp;<sub><sup>概要</sup></sub>

Coleção de **utilitários Python** para as partes repetitivas do trabalho com dados: descompactar lotes de arquivos, dividir e unir planilhas, validar e enriquecer CEPs, calcular distâncias geográficas e escolher a **estratégia de amostragem** certa.

São scripts curtos, comentados e feitos para serem **adaptados**: cada um tem um bloco de configuração no topo com os caminhos e parâmetros.

> Antes de modelar, a base precisa estar **íntegra**, **completa** e **representativa**.

<!-- ═══════════════════════════════ FERRAMENTAS ═══════════════════════════════ -->
## <img src="https://api.iconify.design/tabler/box-multiple.svg?color=%23E11D48" height="24" align="top"/> Ferramentas &nbsp;<sub><sup>道具</sup></sub>

<table>
<tr>
<td align="center" width="33%" valign="top">
<img src="https://api.iconify.design/tabler/chart-dots-3.svg?color=%23E11D48" height="32"/><br>
<a href="./amonstragem.ipynb"><b>Amostragem</b></a><br>
<sub>Aleatória simples, estratificada e balanceada, com quando usar e limitações de cada uma.</sub>
</td>
<td align="center" width="33%" valign="top">
<img src="https://api.iconify.design/tabler/map-pin-search.svg?color=%23E11D48" height="32"/><br>
<a href="./enriquecimento.py"><b>Enriquecimento de CEP</b></a><br>
<sub>Cidade, UF, bairro, lat/lng, código IBGE e DDD via API, com retry, deduplicação e cache em lotes.</sub>
</td>
<td align="center" width="33%" valign="top">
<img src="https://api.iconify.design/tabler/route-2.svg?color=%23E11D48" height="32"/><br>
<a href="./distancia_geo.py"><b>Distância Geográfica</b></a><br>
<sub>Haversine vetorizado com NumPy: distância em km entre dois pontos para a base inteira.</sub>
</td>
</tr>
<tr>
<td align="center" width="33%" valign="top">
<img src="https://api.iconify.design/tabler/circle-check.svg?color=%23E11D48" height="32"/><br>
<a href="./validado_cep.py"><b>Validação de CEP</b></a><br>
<sub>Normaliza hífen, ponto e espaços e confere se sobram exatamente 8 dígitos.</sub>
</td>
<td align="center" width="33%" valign="top">
<img src="https://api.iconify.design/tabler/file-zip.svg?color=%23E11D48" height="32"/><br>
<a href="./dezipar.py"><b>Descompactar em Lote</b></a><br>
<sub>Extrai cada <code>.zip</code> de uma pasta para uma subpasta com o nome do arquivo.</sub>
</td>
<td align="center" width="33%" valign="top">
<img src="https://api.iconify.design/tabler/folders.svg?color=%23E11D48" height="32"/><br>
<a href="./dezipar_em_subpasta.py"><b>Descompactar Recursivo</b></a><br>
<sub>Busca ZIPs em subpastas, testa a integridade, preserva a estrutura e resume sucessos e falhas.</sub>
</td>
</tr>
<tr>
<td align="center" width="33%" valign="top">
<img src="https://api.iconify.design/tabler/table-column.svg?color=%23E11D48" height="32"/><br>
<a href="./esqueleto_tratamento_dados/utils/div_planilhas.py"><b>Dividir Planilhas</b></a><br>
<sub>Quebra um CSV grande em partes menores lendo em <i>chunks</i>, sem estourar a memória.</sub>
</td>
<td align="center" width="33%" valign="top">
<img src="https://api.iconify.design/tabler/table-plus.svg?color=%23E11D48" height="32"/><br>
<a href="./esqueleto_tratamento_dados/utils/unir_planilhas.py"><b>Unir Planilhas</b></a><br>
<sub>Concatena todos os CSVs de uma pasta em uma única base e conta as linhas por arquivo.</sub>
</td>
<td align="center" width="33%" valign="top">
<img src="https://api.iconify.design/tabler/template.svg?color=%23E11D48" height="32"/><br>
<a href="./esqueleto_tratamento_dados"><b>Esqueleto de Tratamento</b></a><br>
<sub>Estrutura-modelo de projeto: notebooks numerados, <code>utils/</code> e dados fora do Git.</sub>
</td>
</tr>
</table>

<!-- ═══════════════════════════════ FLUXO ═══════════════════════════════ -->
## <img src="https://api.iconify.design/tabler/git-merge.svg?color=%23E11D48" height="24" align="top"/> Fluxo de tratamento &nbsp;<sub><sup>流れ</sup></sub>

O [`esqueleto_tratamento_dados`](./esqueleto_tratamento_dados) organiza um projeto de tratamento em etapas numeradas, uma por notebook:

<b><code>00</code> Sanity check de entrada</b><br><sub>Tipos, nulos, duplicados e volumes da base como ela chegou.</sub><br>
<b><code>01</code> Normalização</b><br><sub>Padronização de formatos, chaves e categorias.</sub><br>
<b><code>02</code> Exploração</b><br><sub>Distribuições e relações entre variáveis, já sobre a base limpa.</sub><br>
<b><code>03</code> Sanity check de saída</b><br><sub>Validação da base final antes de seguir para a modelagem.</sub>

Funções de negócio reutilizáveis ficam em `utils/`, os dados (`data/`, `data_in/`, `data_out/`) ficam fora do versionamento e os notebooks passam pelo `nbstripout`, que remove as saídas antes do commit.

<!-- ═══════════════════════════════ AMOSTRAGEM ═══════════════════════════════ -->
## <img src="https://api.iconify.design/tabler/chart-pie.svg?color=%23E11D48" height="24" align="top"/> Guia de amostragem &nbsp;<sub><sup>標本</sup></sub>

Resumo do notebook [`amonstragem.ipynb`](./amonstragem.ipynb), que compara as três estratégias numa base simulada de 1,4 milhão de linhas:

| Estratégia | Como | Quando usar | Cuidado |
|---|---|---|---|
| **Aleatória simples** | `df.sample(n=...)` | Base homogênea, validação rápida | Grupos pequenos podem ficar sub-representados |
| **Estratificada** | `train_test_split(..., stratify=col)` | Manter a proporção de cada grupo (ex.: classes no treino e teste) | Exige conhecer a variável de estratificação |
| **Balanceada** | `groupby(col).apply(lambda x: x.sample(n))` | Classes desbalanceadas, como em fraude | Perde a proporção real e pode enviesar inferências |

<!-- ═══════════════════════════════ USO ═══════════════════════════════ -->
## <img src="https://api.iconify.design/tabler/terminal-2.svg?color=%23E11D48" height="24" align="top"/> Como usar &nbsp;<sub><sup>実行</sup></sub>

```bash
git clone https://github.com/twichhs/ferramentas-para-dados.git
cd ferramentas-para-dados

python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy requests scikit-learn jupyter
```

Os scripts rodam direto com `python <script>.py`. Ajuste antes o bloco **CONFIGURAÇÕES** no topo de cada um (pastas de origem e destino, coluna de CEP, tamanho do lote).

As funções também podem ser importadas:

```python
from validado_cep import validar_cep

validar_cep("01310-100")  # True
validar_cep("1310-100")   # False
```

<!-- ═══════════════════════════════ ESTRUTURA ═══════════════════════════════ -->
## <img src="https://api.iconify.design/tabler/folders.svg?color=%23E11D48" height="24" align="top"/> Estrutura &nbsp;<sub><sup>構成</sup></sub>

```text
ferramentas-para-dados/
├── amonstragem.ipynb             # guia de estratégias de amostragem
├── enriquecimento.py             # CEP → cidade, UF, bairro, lat/lng, IBGE, DDD
├── validado_cep.py               # validação de CEP
├── distancia_geo.py              # distância Haversine em km
├── dezipar.py                    # extração de ZIPs em lote
├── dezipar_em_subpasta.py        # extração recursiva com checagem de integridade
├── esqueleto_tratamento_dados/
│   ├── notebooks/templates/      # 00_sanity_check → 03_sanity_check_output
│   └── utils/                    # dividir e unir planilhas, funções de negócio
└── assets/                       # imagens deste README
```

<img src="assets/divider.svg" width="100%" alt=""/>

<p align="center">
  <sub>Feito por <a href="https://github.com/twichhs"><b>Leonardo Barros</b></a> · Consultor de Analytics · Estatístico · Data Science</sub><br>
  <sub>Soli Deo Gloria</sub>
</p>
