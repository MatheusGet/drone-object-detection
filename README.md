# Detecção e Rastreamento de Drones com Visão Computacional

Projeto de Iniciação Científica desenvolvido por Matheus da Silva Costa, Lucas Amaral Guimarães e colaboradores. O trabalho reúne a construção de um dataset rastreável, procedimentos de filtragem e validação e experimentos de detecção de drones com modelos YOLO.

> **Status:** em desenvolvimento. Os resultados quantitativos serão preenchidos após a conclusão das avaliações. O traço nas tabelas significa que o resultado ainda não foi obtido ou registrado.

## Sumário
1. [Contexto e objetivo](#1-contexto-e-objetivo)
2. [Pipeline](#2-pipeline)
3. [Construção do dataset](#3-construção-do-dataset)
4. [Filtragem e validação](#4-filtragem-e-validação)
5. [Metadados](#5-metadados)
6. [Partições e data leakage](#6-partições-e-data-leakage)
7. [Estratégia de treinamento](#7-estratégia-de-treinamento)
8. [Métricas](#8-métricas)
9. [Resultados futuros](#9-resultados-futuros)
10. [Notebooks](#10-notebooks)
11. [Rastreamento](#11-rastreamento)
12. [Reprodução](#12-reprodução)
13. [Referências](#13-referências)

## 1. Contexto e objetivo

A detecção automática de drones tem aplicações em monitoramento, segurança e controle do espaço aéreo. Identificá-los em cenários reais é desafiador: podem aparecer pequenos, distantes, sob diferentes perspectivas e condições de iluminação, além de serem visualmente semelhantes a pássaros, aviões e helicópteros.

O desempenho de um detector não depende apenas da arquitetura. A diversidade e a qualidade das imagens, a consistência das anotações, a distribuição das partições e o controle de redundâncias também influenciam a confiabilidade da avaliação.

**Objetivo geral:** desenvolver e avaliar um detector de drones por Visão Computacional, utilizando uma base diversificada, organizada e rastreável, como parte de um projeto mais amplo de monitoramento e rastreamento de drones.

## 2. Pipeline

1. Pesquisa e coleta de datasets públicos.
2. Filtragem de duplicatas dentro de cada fonte e em relação à base consolidada.
3. Organização das imagens e dos metadados.
4. Agrupamento de imagens relacionadas, como frames da mesma captura.
5. Divisão em treino, validação e teste.
6. Verificação de redundâncias entre as partições e redução de data leakage.
7. Preparação das variantes: dataset base, aumentado e com imagens sintéticas.
8. Treinamento e avaliação dos modelos YOLO.
9. Análise dos resultados e investigação futura do rastreamento.

Essa sequência permite estudar separadamente a influência da arquitetura e da composição dos dados.

## 3. Construção do dataset

### 3.1. Fontes e classes

Foram pesquisadas fontes em Kaggle, Roboflow Universe, Hugging Face, GitHub e Zenodo, além de bases científicas. A coleta procura representar diferentes distâncias, escalas, perspectivas, ambientes e condições de iluminação.

O dataset contempla exemplos positivos (drones) e exemplos negativos que podem ser confundidos com drones, principalmente aviões, helicópteros e pássaros. Também há imagens sem objeto anotado e registros mistos. Os exemplos negativos ajudam o detector a distinguir drones de outros objetos aéreos e reduzir falsos positivos.

### 3.2. Catálogo de fontes

Quantidades abaixo são as imagens incorporadas registradas no relatório. Valores ausentes permanecem pendentes.

| # | Dataset / fonte | Classes utilizadas | Imagens incorporadas |
|---:|---|---|---:|
| 1 | LRDDv3 – High-Resolution Long-Range Drone Detection Dataset | Drone | 847 |
| 2 | Aerial UAV Thermal Inferred Unified Dataset | Drone | A preencher |
| 3 | Unmanned Aerial Vehicles Dataset (Zenodo) | Drone | 142 |
| 4 | Drone Dataset (UAV), Mehdi Özel | Drone | 38 |
| 5 | Military Drone Swarm and Saturation Attack Dataset | Drone | 64 |
| 6 | Airport Drone Threat and Safety Dataset | Drone | 66 |
| 7 | Drone Detection Dataset, Maryam L. S. Gumel | Drone | 108 |
| 8 | UAV-Bird Detection (Roboflow Universe) | Drone | 264 |
| 9 | Drone vs Bird Dataset, Muhammad Saood Sarwar | Drone e pássaro | 201 drones + 70 pássaros |
| 10 | Seraphim Drone Detection Dataset | Drone | 415 |
| 11 | VisioDect Dataset | Drone | 744 |
| 12 | Drone Dataset, drone-gpmet (Roboflow) | Drone | 55 |
| 13 | Drone Detection Dataset, pathikg (Hugging Face) | Drone | 86 |
| 14 | Aircraft Dataset 2 | Avião | 78 |
| 15 | Airplanes Dataset (Roboflow) | Avião | 54 |
| 16 | Helicopters of DC Dataset (Roboflow) | Helicóptero | 130 |
| 17 | Commercial Aircraft Dataset | Avião e helicóptero | 92 aviões + 87 helicópteros |
| 18 | Multiclass Image Dataset: Airplane and Car | Avião e helicóptero | 56 aviões + 57 helicópteros |
| 19 | Military Aircraft Detection Dataset | Avião | 68 |
| 20 | Final Validation Dataset (Roboflow) | Avião | 79 |
| 21 | Airborne Object Detection (AOD4) | Avião e helicóptero | 88 aviões + 103 helicópteros |
| 22 | Airplane Detection (Roboflow) | Conforme seleção registrada | 89 |
| 23 | Birds Flying Dataset | Pássaro | 178 |
| 24 | Drone vs Bird for YOLO | Pássaro | 98 |
| 25 | AirBirds Dataset, abhi9568 (Hugging Face) | Pássaro | 156 |
| 26 | AirBirds Dataset, yunfei66666 (Hugging Face) | Pássaro | 187 |

A tabela é um catálogo de procedência, não uma soma garantida de arquivos únicos no dataset final. A filtragem pode remover imagens redundantes. Algumas fontes estão identificadas no relatório sem endereço direto; não foi inferido um link para elas.

### 3.3. Inventário físico documentado

O inventário registrado no relatório contabiliza **4.727 arquivos de imagem**:

| Organização | Imagens | Percentual |
|---|---:|---:|
| 83 grupos CAP | 2.888 | 61,10% |
| Pasta NAO_AGRUPADAS | 1.839 | 38,90% |
| **Total** | **4.727** | **100,00%** |

Os grupos CAP reúnem imagens associadas por evidências de captura ou contexto. NAO_AGRUPADAS contém imagens ainda não associadas a um grupo. Esse inventário representa o estado documentado no relatório e deve ser atualizado após novas etapas de agrupamento.

### 3.4. Distribuição de classes registrada

| Grupo | Categoria | Total | Treino | Validação | Teste |
|---|---|---:|---:|---:|---:|
| GROUP001 | Drone | 2.911 | 2.036 | 582 | 292 |
| GROUP002 | Avião | 605 | 422 | 122 | 61 |
| GROUP003 | Helicóptero | 207 | 146 | 40 | 21 |
| GROUP004 | Pássaro | 732 | 510 | 149 | 73 |
| GROUP005 | Outro objeto aéreo | 5 | 4 | 1 | 0 |
| GROUP006 | Sem objeto | 247 | 172 | 49 | 25 |
| GROUP007 | Misto | 22 | 19 | 2 | 1 |

**Nota:** as categorias podem se sobrepor quando uma imagem contém mais de uma classe ou anotação combinada. Portanto, a soma das linhas não deve ser interpretada como quantidade de arquivos únicos. O inventário físico reportado é de 4.727 imagens.

## 4. Filtragem e validação

### 4.1. Filtragem incremental inspirada no FastDup

Foi desenvolvido um fluxo próprio em Python, inspirado na abordagem do FastDup, com limiar de similaridade de referência de **95%**, conforme registrado no relatório.

A inclusão de uma nova fonte ocorre em duas etapas:

1. **Comparação interna:** imagens da nova fonte são comparadas entre si para identificar duplicatas e exemplos excessivamente semelhantes.
2. **Comparação com a base:** as imagens aprovadas são comparadas com o dataset consolidado para evitar reinserir conteúdos redundantes de outras fontes.

### 4.2. Verificação cruzada das partições

O procedimento compara Treinamento × Teste, Validação × Teste e Treinamento × Validação. Os pares críticos são registrados em planilha para inspeção e decisão de remoção.

A estratégia preserva o conjunto de teste: quando uma redundância envolve o teste, a remoção ocorre em treino ou validação. Nas comparações entre treino e validação, a remoção ocorre em uma dessas partições. O procedimento prevê repor imagens removidas de treino ou validação com imagens já filtradas e ainda não incorporadas à base ativa.

### 4.3. Evidências para agrupamento

O relatório descreve métodos complementares:

- **DINOv2:** embeddings visuais recuperam candidatos globalmente semelhantes. Proximidade é triagem, não prova de mesma gravação.
- **ORB e OpenCV:** pontos-chave e descritores comparam detalhes locais do cenário. A quantidade de correspondências isoladamente não confirma associação.
- **ImageHash / pHash:** ajudam a localizar duplicatas ou imagens quase idênticas após pequenas alterações de escala ou compressão.
- **Sequência, metadados e inspeção visual:** nomes, identificadores e procedência são evidências auxiliares; a inspeção considera o conteúdo interno dos grupos.

## 5. Metadados

Foi definida uma planilha de catalogação e um dicionário de metadados para registrar informações de cada imagem, padronizar o processo e preservar a rastreabilidade.

Os arquivos CSV de apoio estão na pasta **[metadados/](https://github.com/MatheusGet/drone-object-detection/tree/main/metadados)**. Eles podem ser abertos diretamente no GitHub ou baixados e importados no Excel:

| Arquivo | Conteúdo |
|---|---|
| [Catálogo – dicionário de metadados](metadados/Catalogo_Drone_Dicionario.csv) | 63 definições de campos, tipos, descrições e valores permitidos. |
| [Grupos de classe](metadados/Catalogo_Drone_Grupos_de_classe.csv) | Quantidade de imagens por classe e distribuição indicada entre treino, validação e teste. |
| [Grupos de captura](metadados/Catalogo_Drone_Grupos_de_captura.csv) | 83 grupos CAP e a linha NAO_AGRUPADAS, com quantidade, classes predominantes e partição. |
| [Resumo por partição](metadados/Catalogo_Drone_Resumo_por_particao.csv) | Contagem geral de 4.727 imagens: 3.309 treino, 945 validação e 473 teste. |

**Sobre o catálogo completo por imagem:** o arquivo original `Catalogo_Drone(Catalog).csv` contém 4.727 registros e 27 colunas. Ele ainda não foi publicado nesta pasta; por enquanto, os CSVs acima documentam o dicionário, os grupos e a distribuição geral.

| Campo | Significado |
|---|---|
| image_id | Identificador único da imagem. |
| filename | Nome do arquivo. |
| width / height | Dimensões em pixels. |
| image_origin | Origem: real ou sintética, por exemplo. |
| source_dataset | Dataset de procedência. |
| sha256 | Hash para integridade e identificação de arquivos idênticos. |
| parent_group_id | Relação com imagem ou grupo de referência, quando aplicável. |
| capture_group_id | Grupo de captura ao qual a imagem pertence. |
| object_class | Classe ou classes anotadas. |
| drone_type | Tipo de drone, quando conhecido. |
| background_type | Tipo de ambiente ou cenário. |
| lighting_condition | Condição de iluminação. |
| weather_condition | Condição climática, quando disponível. |
| view_angle | Ângulo de observação. |
| scale_category | Categoria de escala aparente. |
| split_group_id | Grupo usado para manter imagens relacionadas na mesma partição. |
| partition | Treino, validação ou teste. |

Informações desconhecidas não devem ser inferidas. A estrutura também contempla imagens sintéticas: image_origin identifica sua natureza e parent_group_id pode relacioná-las à imagem ou grupo de referência. Isso ajuda a evitar que versões derivadas de uma mesma origem sejam distribuídas entre partições diferentes.

### 5.1. Dataset base organizado para YOLO

A versão organizada do dataset segue a estrutura padrão de partições YOLO e está documentada na pasta [Data_base/](Data_base/):

```text
Data_base/
├── data.yaml
├── train/
│   ├── images/
│   └── labels/
├── valid/
│   ├── images/
│   └── labels/
└── test/
    ├── images/
    └── labels/
```

O pacote enviado para esta etapa contém **4.727 imagens e 4.727 arquivos de rótulo**, distribuídos da seguinte forma:

| Partição | Imagens | Rótulos |
|---|---:|---:|
| train | 3.309 | 3.309 |
| valid | 945 | 945 |
| test | 473 | 473 |
| **Total** | **4.727** | **4.727** |

A conferência do ZIP confirmou a integridade do arquivo e a correspondência entre imagens e rótulos pelo nome-base, sem imagens sem anotação correspondente ou rótulos órfãos.

O arquivo [data.yaml](Data_base/data.yaml) define duas classes: `0 = Nao drone` e `1 = drone`. Ele aponta para as imagens de treino, validação e teste. A pasta também contém instruções de organização e importação.

**Como obter os arquivos:** utilize o arquivo `Data_Base.zip` enviado nesta conversa e extraia seu conteúdo preservando as pastas. Em seguida, use a pasta extraída para importar o dataset no Roboflow, selecionando o formato YOLO adequado. O pacote foi organizado localmente e **não é uma exportação emitida pelo Roboflow**.

**Nota de armazenamento:** o ZIP possui aproximadamente 150 MB e milhares de arquivos. Para evitar inserir milhares de arquivos binários diretamente no histórico comum do Git, a estrutura de diretórios e os arquivos de configuração estão versionados aqui, mas as imagens e labels não foram enviados ao GitHub nesta etapa. Para versionar o dataset completo, configure Git LFS ou use armazenamento de dados dedicado. A licença das imagens deve ser verificada nas fontes originais.

## 6. Partições e data leakage

A divisão considera a relação entre imagens, não apenas a quantidade de arquivos. Frames do mesmo vídeo ou imagens de uma mesma captura/contexto devem ficar na mesma partição. O relatório também descreve destinar imagens de um mesmo dataset à mesma partição.

- **Treino:** ajusta os parâmetros do modelo.
- **Validação:** acompanha o treinamento e orienta decisões.
- **Teste:** reservado à avaliação final.

Essa separação reduz **data leakage**. Se imagens quase idênticas ou da mesma gravação aparecerem no treino e no teste, a avaliação pode ficar artificialmente otimista. Por isso, o teste é preservado durante a limpeza.

## 7. Estratégia de treinamento

### 7.1. Modelos

A estratégia contempla YOLOv8, YOLO11 e YOLO26, cada uma nas escalas Nano (n), Small (s) e Medium (m), totalizando **nove configurações por variante de dataset**. A seleção foi baseada nos testes preliminares descritos nos relatórios.

### 7.2. Três condições experimentais

**A. Dataset base**

Conjunto consolidado após coleta, filtragem, catalogação, agrupamento e validação. É a referência para os demais experimentos.

**B. Dataset com Data Augmentation**

O relatório especifica três transformações:

- Blur (desfoque) de **1,8 pixels**;
- Noise (adição de ruído) de **1,01%**;
- Rotate (rotação) de **90 graus**.

As transformações são aplicadas **exclusivamente às imagens da partição de treinamento**. Validação e teste permanecem inalterados, preservando a independência da avaliação. O objetivo é ampliar a variabilidade visual e investigar o efeito na generalização.

**C. Dataset com imagens sintéticas**

Será realizado um experimento com imagens sintéticas produzidas no projeto e incorporadas à partição de treino. O objetivo é avaliar se exemplos gerados artificialmente ampliam a diversidade visual e contribuem para a detecção. A origem e as relações devem permanecer registradas nos metadados.

### 7.3. Configurações gerais de treinamento

O relatório de metodologia estabelece:

| Parâmetro | Configuração |
|---|---:|
| Batch size | 8 |
| Máximo de épocas | 300 |
| Early Stopping (patience) | 50 épocas |
| Resolução de entrada | 960 × 960 pixels |
| Otimizador | Auto |

Os valores devem ser conferidos com os argumentos efetivamente utilizados em cada execução. Diferenças de configuração devem ser registradas para não comparar experimentos como se fossem equivalentes.

### 7.4. Intuito da comparação

A estratégia investiga duas questões: (1) o efeito da geração e escala da arquitetura YOLO, mantendo a composição do dataset constante; e (2) o efeito do aumento de dados e das imagens sintéticas, mantendo modelo, partições e protocolo de avaliação equivalentes sempre que possível.

Assim será possível observar se a diversidade adicional melhora a identificação de drones, reduz falsos positivos em pássaros e aeronaves e se o ganho justifica o custo computacional.

## 8. Métricas

- **Recall:** proporção dos objetos reais que foram detectados; ajuda a medir drones não identificados.
- **Precision:** proporção das detecções que estão corretas; ajuda a avaliar falsos positivos.
- **mAP@50:** média da precisão média com IoU de pelo menos 0,50.
- **mAP@50-95:** média da precisão média em limiares IoU de 0,50 a 0,95, com passo 0,05.
- **F1-score:** média harmônica entre Precision e Recall.

As métricas devem ser obtidas com o mesmo protocolo e sobre o conjunto de teste reservado. A análise deve considerar o equilíbrio entre elas.

## 9. Tabelas de resultados futuros

Os traços representam resultados ainda não preenchidos.

### 9.1. Dataset base

| Modelo | Recall | Precision | mAP@50 | mAP@50-95 | F1-score |
|---|---:|---:|---:|---:|---:|
| YOLO26n | — | — | — | — | — |
| YOLO26s | — | — | — | — | — |
| YOLO26m | — | — | — | — | — |
| YOLO11n | — | — | — | — | — |
| YOLO11s | — | — | — | — | — |
| YOLO11m | — | — | — | — | — |
| YOLOv8n | — | — | — | — | — |
| YOLOv8s | — | — | — | — | — |
| YOLOv8m | — | — | — | — | — |

### 9.2. Dataset com Data Augmentation

| Modelo | Recall | Precision | mAP@50 | mAP@50-95 | F1-score |
|---|---:|---:|---:|---:|---:|
| YOLO26n | — | — | — | — | — |
| YOLO26s | — | — | — | — | — |
| YOLO26m | — | — | — | — | — |
| YOLO11n | — | — | — | — | — |
| YOLO11s | — | — | — | — | — |
| YOLO11m | — | — | — | — | — |
| YOLOv8n | — | — | — | — | — |
| YOLOv8s | — | — | — | — | — |
| YOLOv8m | — | — | — | — | — |

### 9.3. Dataset com imagens sintéticas

| Modelo | Recall | Precision | mAP@50 | mAP@50-95 | F1-score |
|---|---:|---:|---:|---:|---:|
| YOLO26n | — | — | — | — | — |
| YOLO26s | — | — | — | — | — |
| YOLO26m | — | — | — | — | — |
| YOLO11n | — | — | — | — | — |
| YOLO11s | — | — | — | — | — |
| YOLO11m | — | — | — | — | — |
| YOLOv8n | — | — | — | — | — |
| YOLOv8s | — | — | — | — | — |
| YOLOv8m | — | — | — | — | — |

A comparação conjunta deve ajudar a identificar o modelo mais adequado, o efeito do augmentation e a contribuição das imagens sintéticas para a generalização em imagens reais, considerando também falsos positivos e custo computacional.

## 10. Notebooks

| Etapa | Notebook | Finalidade |
|---|---|---|
| 01 | 01_filtragem_fastdup.ipynb | Filtragem incremental de imagens duplicadas e semelhantes. |
| 02 | 02_validacao_dataset.ipynb | Comparação entre treino, validação e teste e identificação de redundâncias. |
| 03 | 03_treinamento_yolo.ipynb | Treinamento e avaliação das configurações YOLO. |

Notebooks atualmente utilizados no Colab:

- [Filtragem de imagens – FastDup](https://colab.research.google.com/drive/1b86Ily5XP0ZgvAVPDIRKhYvmPiE7Qu9C)
- [Validação do dataset](https://colab.research.google.com/drive/1CqVETsx3AW9T9akydvwEX56thirdS4xc)
- [Treinamento YOLO](https://colab.research.google.com/drive/1gh1iBBw9ufYmIOaoq-EkRedGi6BrVLM_?authuser=3#scrollTo=qWgWo1OmLbFO)

Os arquivos .ipynb devem ser incluídos na pasta notebooks/ após revisão. **Antes de publicar, remova credenciais, tokens e chaves de API dos notebooks.** Não inclua segredos no histórico do Git.

## 11. Rastreamento com Filtro de Kalman

A detecção localiza objetos em cada frame; o rastreamento procura acompanhar a trajetória ao longo do tempo. O relatório apresenta o **Filtro de Kalman** como possibilidade para apoiar essa etapa.

O filtro combina o estado anterior com novas medições e opera em duas fases:

- **Predição:** estima onde o objeto provavelmente estará no próximo instante.
- **Atualização:** incorpora a nova medição do detector e ajusta a estimativa.

Pode estimar posição horizontal (X), posição vertical (Y), velocidade horizontal (Vx) e velocidade vertical (Vy). Isso pode ajudar a suavizar oscilações e manter uma estimativa durante falhas temporárias. A integração do rastreamento é uma perspectiva complementar aos experimentos de detecção.

## 12. Como reproduzir

1. Obtenha os datasets de origem e confira suas licenças.
2. Organize imagens e anotações conforme os notebooks.
3. Execute a filtragem incremental.
4. Atualize o catálogo de metadados e os grupos de captura.
5. Organize treino, validação e teste mantendo imagens relacionadas juntas.
6. Execute a validação cruzada e revise os pares identificados.
7. Prepare a variante experimental: base, augmentation ou sintética.
8. Execute os treinamentos e registre os parâmetros efetivamente utilizados.
9. Avalie no conjunto de teste reservado.
10. Atualize as tabelas com os resultados reais.

Estrutura sugerida:

    drone-object-detection/
    ├── README.md
    ├── notebooks/
    │   ├── 01_filtragem_fastdup.ipynb
    │   ├── 02_validacao_dataset.ipynb
    │   └── 03_treinamento_yolo.ipynb
    ├── metadados/
    │   ├── Catalogo_Drone_Dicionario.csv
    │   ├── Catalogo_Drone_Grupos_de_classe.csv
    │   ├── Catalogo_Drone_Grupos_de_captura.csv
    │   └── Catalogo_Drone_Resumo_por_particao.csv
    ├── docs/
    │   └── estrategia_experimental.md
    └── articles/
        └── README.md

Os datasets podem ter tamanho elevado e licenças próprias. O repositório deve documentar como obter os dados, sem redistribuir imagens de terceiros sem autorização.

## 13. Referências

### Arquiteturas e fundamentos

- [Ultralytics – YOLO26](https://docs.ultralytics.com/models/yolo26)
- [Ultralytics – YOLO11](https://docs.ultralytics.com/models/yolo11)
- [Ultralytics – YOLOv8](https://docs.ultralytics.com/models/yolov8)
- [Ultralytics – documentação](https://docs.ultralytics.com/)
- [YOLO26: Unified Real-Time End-to-End Vision Models (arXiv)](https://arxiv.org/abs/2606.03748)
- [Deep Learning with Python – Object Detection](https://deeplearningwithpython.io/chapters/chapter12_object-detection/)

### Datasets utilizados na construção da base

A lista abaixo reúne as 26 fontes identificadas no catálogo de procedência do relatório quinzenal. Os links foram transcritos dos endereços associados às referências no documento. As quantidades de imagens incorporadas e as classes selecionadas estão descritas na seção [3.2 – Catálogo de fontes](#32-catálogo-de-fontes).

1. **LRDDv3 – High-Resolution Long-Range Drone Detection Dataset.** Knut Peterson et al.  
   [Artigo / dataset](https://arxiv.org/html/2605.25942v1)
2. **Aerial UAV Thermal Inferred Unified Dataset.** Umut Tuygurr.  
   [Kaggle](https://www.kaggle.com/datasets/umuttuygurr/aerial-uav-thermal-inferred-unified-dataset)
3. **Unmanned Aerial Vehicles Dataset.** Rafael Makrigiorgis, Nicolas Souli e Panayiotis Kolios; KIOS Research and Innovation Center of Excellence, University of Cyprus.  
   [Zenodo](https://zenodo.org/records/7477569)
4. **Drone Dataset (UAV).** Mehdi Özel.  
   [Kaggle](https://www.kaggle.com/datasets/dasmehdixtr/drone-dataset-uav)
5. **Military Drone Swarm and Saturation Attack Dataset.** Simuletic.  
   [Kaggle](https://www.kaggle.com/datasets/simuletic/military-drone-swarm-and-saturation-attack-dataset)
6. **Airport Drone Threat and Safety Dataset.** Simuletic.  
   [Kaggle](https://www.kaggle.com/datasets/simuletic/airport-drone-threat-and-safety-dataset)
7. **Drone Detection Dataset.** Maryam L. S. Gumel.  
   [Kaggle](https://www.kaggle.com/datasets/maryamlsgumel/drone-detection-dataset)
8. **UAV-Bird Detection.** yolodronebirddt.  
   [Roboflow Universe](https://universe.roboflow.com/yolodronebirddt/uav-bird-detection-qtoie)
9. **Drone vs Bird Dataset.** Muhammad Saood Sarwar.  
   [Kaggle](https://www.kaggle.com/datasets/muhammadsaoodsarwar/drone-vs-bird)
10. **Seraphim Drone Detection Dataset.** Seraphim Defence Systems.  
    [GitHub](https://github.com/Seraphim-Defence-Systems/seraphim-drone-detection-dataset)
11. **VisioDect Dataset – Aerial Dataset for Scenario-Based Multi-Drone Detection and Identification.** IEEE DataPort.  
    [IEEE DataPort](https://ieee-dataport.org/documents/visiodect-dataset-aerial-dataset-scenario-based-multi-drone-detection-and-identification)
12. **Drone Dataset.** drone-gpmet.  
    [Roboflow Universe](https://universe.roboflow.com/drone-gpmet/drone-xyhff)
13. **Drone Detection Dataset.** pathikg.  
    [Hugging Face](https://huggingface.co/datasets/pathikg/drone-detection-dataset)
14. **Aircraft Dataset 2.** Vastech90.  
    [Kaggle](https://www.kaggle.com/datasets/vastech90/aircraft-dataset2)
15. **Airplanes Dataset.** yolo-7zf46.  
    [Roboflow Universe](https://universe.roboflow.com/yolo-7zf46/airplanes-ecccl)
16. **Helicopters of DC Dataset.** helicoptersofdc.  
    [Roboflow Universe](https://universe.roboflow.com/helicoptersofdc/helicopters-of-dc-ghwuq/browse?browseQuery=true)
17. **Commercial Aircraft Dataset.** Nely G.  
    [Kaggle](https://www.kaggle.com/datasets/nelyg8002000/commercial-aircraft-dataset)
18. **Multiclass Image Dataset: Airplane and Car.** Abtab M.  
    [Kaggle](https://www.kaggle.com/datasets/abtabm/multiclassimagedatasetairplanecar)
19. **Military Aircraft Detection Dataset.** a2015003713.  
    [Hugging Face](https://huggingface.co/datasets/a2015003713/military-aircraft-detection-dataset)
20. **Final Validation Dataset.** convert-najfr.  
    [Roboflow Universe](https://universe.roboflow.com/convert-najfr/finalvalidation-hopefully)
21. **Airborne Object Detection (AOD4).** Airborne Object Detection.  
    [Roboflow Universe](https://universe.roboflow.com/airborne-object-detection/airborne-object-detection-4-aod4)
22. **Airplane Detection.** proyectotfg.  
    [Roboflow Universe](https://universe.roboflow.com/proyectotfg/airplane-detection-fmc08)
23. **Birds Flying Dataset.** Nely G.  
    [Kaggle](https://www.kaggle.com/datasets/nelyg8002000/birds-flying)
24. **Drone vs Bird for YOLO.** Romsham.  
    [Kaggle](https://www.kaggle.com/datasets/romsham/dronevsbird-foryolo)
25. **AirBirds Dataset.** abhi9568.  
    [Hugging Face](https://huggingface.co/datasets/abhi9568/AirBirds/tree/main)
26. **AirBirds Dataset.** yunfei66666.  
    [Hugging Face](https://huggingface.co/datasets/yunfei66666/AirBirds/tree/main)

**Observação:** os nomes, autores/publicadores e links acima seguem o catálogo apresentado no relatório quinzenal (seção 3.2, páginas 5–8). A inclusão de uma fonte nesta lista não implica que todas as imagens originais tenham sido incorporadas integralmente ao dataset final; as quantidades efetivamente selecionadas estão registradas na tabela do catálogo.
---

**Uso acadêmico:** este repositório documenta um projeto em desenvolvimento. Ao reutilizar códigos, metadados ou procedimentos, cite o repositório e verifique as licenças das bases originais. A publicação do código não significa que imagens de terceiros possam ser redistribuídas livremente.
