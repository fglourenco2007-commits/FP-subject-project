# Observação de Exoplanetas

Projeto da unidade curricular de **Fundamentos da Programação** (Instituto Superior Técnico, Universidade de Lisboa).

Sistema em Python para planear campanhas de observação de exoplanetas: lê catálogos de estrelas e planetas, calcula trânsitos, escolhe os melhores alvos e distribui as observações por uma rede de telescópios, minimizando o esforço de reorientação das antenas.

## Funcionalidades

### Fase 1: Catálogo e planeamento
- **Catálogo de estrelas, planetas e sistemas** com validação de dados (`create_star`, `create_planet`, `create_system`, `create_catalog`).
- **Leitura de ficheiros CSV** de exoplanetas (`read_catalog`).
- **Qualificação de alvos**: profundidade do trânsito em ppm (aritmética inteira) e observabilidade por magnitude e duração.
- **Fronteira observável**: eliminação de alvos cientificamente redundantes e ordenação por prioridade científica.
- **Geração de trânsitos** previstos durante uma campanha.
- **Construção do plano de observação**: seleção do maior número de trânsitos compatíveis (*interval scheduling*), com desempate por prioridade.

### Fase 2: Instalação de telescópios
- **Instalação (`Facility`)** com catálogo e rede de telescópios (`create_telescope`, `assign_star`, `set_telescope_target`, `read_facility`).
- **Custo de orientação** entre estrelas com a fórmula de Haversine (`compute_angle`, `compute_cost`).
- **Distribuição ótima de telescópios**:
  - `distribute_scopes_min`: menor esforço total possível;
  - `distribute_scopes_alloc`: esforço mínimo e a sequência de telescópios que o atinge;
  - `distribute_scopes_final_pos`: número de configurações finais distintas entre as alocações ótimas.

## Algoritmo de distribuição

Em vez de testar todas as alocações (exponencial no número de trânsitos), o projeto usa **programação dinâmica sobre estados**: cada estado é a posição (estrela apontada) de cada telescópio, e mantém-se apenas o menor custo para chegar a cada estado. Alocações distintas que levam à mesma configuração são fundidas, o que permite resolver planos de dezenas de trânsitos em tempo reduzido.

## Estrutura

```
.
├── project.py                  # implementação
├── exoplanetas.csv             # catálogo de exemplo
├── telescopes_*.csv            # ficheiros de telescópios de exemplo
└── testes_publicos_proj2_v1.py # testes públicos (pytest)
```

## Como executar os testes

Requer Python 3.10+ e `pytest`.

```bash
pip install pytest
pytest testes_publicos_proj2_v1.py
```

## Restrições do projeto

Apenas é permitido importar as bibliotecas `math`, `queue` e `dataclasses`.

## Autor

Francisco Guerra Lourenço

<o teu nome>
