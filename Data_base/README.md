# Data_base

Dataset YOLO organizado em três partições: `train`, `valid` e `test`. Cada partição contém `images/` e `labels/`, com associação entre arquivos pelo nome-base.

## Estrutura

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

## Classes

- `0`: Nao drone
- `1`: drone

## Inventário do pacote recebido

| Partição | Imagens | Rótulos |
|---|---:|---:|
| train | 3.309 | 3.309 |
| valid | 945 | 945 |
| test | 473 | 473 |
| **Total** | **4.727** | **4.727** |

A verificação do ZIP não encontrou erros de integridade, imagens sem rótulo correspondente ou rótulos sem imagem correspondente.

## Importação

O pacote original `Data_Base.zip` contém os arquivos de imagem e anotação. Extraia seu conteúdo preservando a estrutura de pastas. Para treinamento local com Ultralytics, use este arquivo `data.yaml`; para importar no Roboflow, selecione o formato YOLO apropriado e envie a pasta extraída.

**Observação sobre o repositório:** os arquivos binários do dataset não estão versionados nesta pasta. O ZIP recebido tem aproximadamente 150 MB e contém milhares de arquivos; mantenha os dados em armazenamento próprio ou configure Git LFS antes de versioná-los. Os diretórios abaixo são apenas marcadores da estrutura esperada.

Este pacote foi organizado localmente para uso/importação e não é uma exportação emitida pelo Roboflow. A licença de uso das imagens deve ser verificada nas fontes originais.
