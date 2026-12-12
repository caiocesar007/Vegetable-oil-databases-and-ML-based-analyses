# Metadados dos óleos vegetais

O arquivo [`metadados_oleos.csv`](metadados_oleos.csv) reúne os metadados taxonômicos, botânicos e de classificação biogeográfica dos óleos vegetais usados no estudo *Uma Estrutura Quimiométrica Baseada em Aprendizado de Máquina para a Classificação de Óleos Vegetais a partir de Perfis de Ácidos Graxos*.

## Visão geral

- **Registros:** 102 (um por óleo ou matriz vegetal)
- **Variáveis:** 10 colunas
- **Classes:** 19 registros amazônicos (18,6%) e 83 não amazônicos (81,4%)
- **Registros sinalizados para revisão:** 9
- **Formato:** CSV (UTF-8)

Uma mesma espécie pode aparecer em mais de uma linha quando partes diferentes da planta são analisadas. Exemplos: *Platonia insignis* (gordura e polpa do bacuri), *Astrocaryum vulgare* (polpa e amêndoa do tucumã) e *Garcinia brasiliensis* (polpa e semente do bacupari).

## Dicionário de variáveis

| Coluna | Tipo | Descrição |
|---|---|---|
| `Oil` | texto | Nome comum ou identificador do óleo/matriz vegetal. |
| `nome_cientifico` | texto | Nome científico da espécie. Pode conter níveis incompletos (ex.: `sp.`). |
| `familia` | texto | Família botânica da espécie. |
| `parte_planta` | texto | Parte da planta de onde o óleo foi obtido (semente, polpa, amêndoa, gérmen, farelo, folha, fruto, bulbo etc.). |
| `origem_regiao` | texto | Categoria regional: `Amazônia` ou `Outras`. |
| `revisar` | booleano | `True` indica que o registro tem alguma informação a ser conferida; `False` indica ausência de alerta. |
| `nota` | texto | Observação sobre o registro (ex.: confirmar espécie, sinônimos, mudança de família). Pode estar vazia. |
| `genero` | texto | Gênero botânico extraído do nome científico. |
| `rotulo_origem` | texto | Rótulo binário usado na classificação: `amazônico` ou `não-amazônico`. |
| `familia_alvo` | texto | Família usada como variável de agrupamento (LOFO). Famílias menos representadas são agrupadas como `Outras`. |

## Exemplo de linhas

| Oil | nome_cientifico | familia | parte_planta | origem_regiao | revisar | nota | genero | rotulo_origem | familia_alvo |
|---|---|---|---|---|---|---|---|---|---|
| Soybean | Glycine max | Fabaceae | semente | Outras | False | | Glycine | não-amazônico | Fabaceae |
| Olive | Olea europaea | Oleaceae | polpa (mesocarpo) | Outras | False | | Olea | não-amazônico | Outras |
| Babassu | Attalea speciosa | Arecaceae | amêndoa | Amazônia | False | Ocorre também em zona de transição | Attalea | amazônico | Arecaceae |
| Pracaxi | Pentaclethra macroloba | Fabaceae | semente | Amazônia | False | | Pentaclethra | amazônico | Fabaceae |
| Guava | Psidium guajava | Myrtaceae | semente | Amazônia | True | Espécie de ampla distribuição | Psidium | amazônico | Outras |

## Definição das classes

- **`amazônico`**: espécies originárias da região amazônica, independentemente de sua distribuição atual (podem ser cultivadas em outras regiões).
- **`não-amazônico`**: espécies cuja origem biogeográfica não está associada à Amazônia.

> **Importante:** a origem é um atributo da **espécie**, não do lote analisado. Os rótulos não indicam onde a amostra foi cultivada, coletada ou comercializada.

## Registros sinalizados para revisão

A coluna `revisar` marca registros (`True`) com incerteza taxonômica ou de procedência da informação:

- **Palm** (*Elaeis guineensis*): perfil compatível com óleo de mesocarpo; confirmar na fonte;
- **Pumpkin seed** (*Cucurbita* sp.): espécie não especificada;
- **Peony seed** (*Paeonia* sp.): confirmar espécie;
- **Canola**: cultivar de *B. napus* (ou *B. rapa*);
- **Mahua**: confirmar espécie (*M. longifolia* ou *M. indica*);
- **Passion seed** e **Guava**: espécies de ampla distribuição;
- **Tucumã** e **Tucumã kernel**: confirmar parte usada.

`True` **não** significa que o registro esteja errado, apenas que merece conferência nas fontes originais. A coluna `nota` também pode conter observações em registros com `revisar = False` (ex.: mostarda, sinônimos e mudanças de família).

## Observações de uso

- `familia_alvo` é uma variável de agrupamento e pode diferir da coluna `familia` nos registros agrupados como `Outras`.
- Os nomes científicos seguem a curadoria do conjunto de dados e podem conter grafias a corrigir (ex.: `Annona squamosal`, `Carthamus tintorius`, `Amaranth caudatus`).
- Este arquivo contém apenas metadados. Os perfis de ácidos graxos são fornecidos separadamente.
- Ao importar o CSV, confira a codificação (UTF-8) e o separador.

## Como carregar em Python

```python
import pandas as pd

meta = pd.read_csv("metadados_oleos.csv")
print(meta["rotulo_origem"].value_counts())
```

## Citação

Se utilizar estes dados, cite o artigo correspondente e respeite as condições de uso das fontes bibliográficas originais.
## Artigo relacionado

Pedroza, W. O., Lima, E. S., Costa, D. S., Conrado, E. C. A., & Florindo, C. C. F. (2026). Aprendizado de Máquina Aplicado à Análise Composicional e à Previsão de Propriedades Físico-Químicas de Óleos e Gorduras Vegetais. *Revista Tópicos, 4*(40), 1–23. [https://doi.org/10.70773/revistatopicos/795956386](https://doi.org/10.70773/revistatopicos/795956386)
