# astar-romenia
Busca A* de Arad a Bucareste (Russell & Norvig, cap. 3),
feita em 6 fases na disciplina Engenharia de Software.

**Aluno(a):** Gustavo Pignata

## Sobre o projeto
Implementação passo a passo do algoritmo de busca informada **A\*** em Python para encontrar o caminho mais curto entre **Arad** e **Bucharest** no mapa da Romênia. 

O algoritmo escolhe qual caminho explorar usando a fórmula:
`f(n) = g(n) + h(n)`
* **g(n):** custo real acumulado desde a cidade de origem até a cidade atual.
* **h(n):** heurística (distância estimada em linha reta da cidade atual até Bucharest).
* **f(n):** custo total estimado do trajeto.

## Estrutura do repositório
* `mapa.py`: contém o grafo com as estradas/distâncias (`mapa_romenia`) e a tabela de distância em linha reta até Bucharest (`heuristica_bucareste`).
* **Fase 1:** leitura e exploração básica dos dados do mapa e da heurística.
* **Fase 2 (`fase2_caminhos.py`):** cálculo de custo de estradas, caminhos completos e valores de `g`, `h` e `f`.
* **Fase 3 (`fase3_fronteira.py`):** criação do nó de busca `(f, g, cidade, caminho)`, expansão de vizinhos e ordenação da fronteira.
* **Fase 4:** controle de cidades já visitadas (`explorados`) para evitar loops e caminhos repetidos.
* **Fase 5:** laço principal da busca A* expandindo a fronteira até alcançar o destino.
* **Fase 6 (`a_estrela.py`):** versão final completa e organizada do algoritmo.
* `desafio1.py`, `desafio2.py`, `desafio3.py`: scripts extras com exercícios de fixação de cada etapa.

## Como executar
Certifique-se de ter o **Python 3** instalado e rode os arquivos pelo terminal dentro da pasta do projeto:

```bash
python a_estrela.py
```

Para rodar os scripts das fases ou exercícios individualmente:
```bash
python fase2_caminhos.py
python fase3_fronteira.py
```

## Resultado esperado (Arad -> Bucharest)
* **Melhor rota:** `Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest`
* **Custo total:** `418 km`
