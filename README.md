# 🗺️ Seminário: GeoPandas - Análise de Dados Espaciais com Python

Este repositório contém os materiais utilizados no seminário sobre a biblioteca **GeoPandas**, apresentando seus conceitos fundamentais e uma demonstração prática.

## 🎯 Objetivo

O objetivo deste seminário é introduzir a biblioteca `GeoPandas`, explicando **o que é**, **para que serve** e **como funciona** na prática para manipulação e visualização de dados geoespaciais em Python.

---

## 📂 Conteúdo do Repositório

* **`apresentacao.pdf`**: Slides da apresentação.
* **`geopandas.ipynb`**: Um Jupyter Notebook com o código de demonstração, mostrando como carregar, analisar e plotar dados espaciais.
* **`requirements.txt`**: Lista de bibliotecas Python necessárias para executar o notebook.

---

## 🚀 Como Executar a Demonstração

Para executar o código de demonstração (`geopandas.ipynb`), você pode usar o [Google Colab](https://colab.research.google.com/) (opção recomendada, pois não exige instalação local) ou configurar um ambiente local.

### 1. Opção (Google Colab)

1.  Acesse o [Google Colab](https://colab.research.google.com/).
2.  Faça o upload do arquivo `geopandas.ipynb`.
3.  A primeira célula do notebook (marcada com `# !pip install geopandas matplotlib`) irá instalar tudo o que você precisa.

### 2. Opção (Ambiente Local)

Se você prefere rodar localmente, siga estes passos no seu terminal:

1.  Clone o repositório:
    ```bash
    git clone [https://github.com/lizziefg/Seminario-Geopandas.git](https://github.com/lizziefg/Seminario-Geopandas.git)
    cd SEU-REPOSITORIO
    ```

2.  (Recomendado) Crie um ambiente virtual:
    ```bash
    python -m venv venv
    source venv/bin/activate  # No Windows: venv\Scripts\activate
    ```

3.  Instale as dependências:
    ```bash
    pip install -r requirements.txt
    ```

4.  Inicie o Jupyter Notebook:
    ```bash
    jupyter notebook geopandas.ipynb
    ```

---

## 📚 Resumo da Biblioteca (O que foi visto)

### O que é?
GeoPandas é uma biblioteca open-source que estende os tipos de dados do **Pandas** para permitir operações espaciais em geometrias. Essencialmente, é o **Pandas com poderes de Sistema de Informação Geográfica**.

### Como Funciona?
O coração do GeoPandas é o `GeoDataFrame`, que é um `DataFrame` do Pandas com uma coluna especial chamada `"geometry"`. Esta coluna armazena as geometrias (Pontos, Linhas, Polígonos) de cada registro.

### Para que Serve?
* Ler e escrever formatos de dados espaciais (Shapefile, GeoJSON, etc.).
* Realizar análises espaciais (junções, *buffers*, sobreposições).
* Criar visualizações de mapas (como mapas coropléticos) de forma simples e rápida.