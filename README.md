# Rick and Morty

[![CI](https://github.com/dimasmikael/desafio_rick_and_morty/actions/workflows/ci.yml/badge.svg)](https://github.com/dimasmikael/desafio_rick_and_morty/actions/workflows/ci.yml)

App Flutter que lista os personagens da série pela API pública GraphQL [rickandmortyapi.com](https://rickandmortyapi.com) e mostra os detalhes de cada um. Foi feito em 2022 para o processo seletivo da EduQ e atualizado em 2026 para rodar no Flutter atual.

| Lista | Detalhes |
|:---:|:---:|
| <img src="lib/screenshots/Screenshot_homeview.png" width="260" alt="Lista horizontal de personagens com campo de busca"> | <img src="lib/screenshots/Screenshot_detailsview.png" width="260" alt="Detalhes do personagem Rick Sanchez"> |

## O que faz

- Lista os personagens e carrega a página seguinte ao chegar ao fim da rolagem
- Filtra por nome ou status entre os personagens já carregados
- Mostra gênero, status e localização na tela de detalhes
- Guarda as imagens em cache

## Arquitetura

```mermaid
flowchart LR
    V["Telas (HomeView, DetailsCharacterView)"] --> C[CharacterController]
    C --> G["Cliente GraphQL (graphql_flutter)"]
    G --> API[(rickandmortyapi.com)]
    C --> M[CharacterModel / LocationModel]
    M --> V
    V --> S["Serviços compartilhados: alerta, loading, cores"]
```

```
lib/
├── controllers/   # busca e conversão dos personagens
├── models/        # CharacterModel e LocationModel
├── views/         # lista e detalhes
└── shared/        # cliente GraphQL, barra, cartões, imagem, estilos
```

## O que eu faria diferente hoje

- **Estado fora da tela.** A `HomeView` controla paginação, carregamento e erro com `setState`. Eu usaria Cubit, com estados explícitos.
- **Cliente injetado.** O controller cria o próprio cliente, e os testes dependem da API real. Com injeção, eles rodariam sem rede e cobririam erros.
- **Paginação protegida.** Hoje nada impede duas cargas ao mesmo tempo nem detecta a última página.
- **Busca no servidor.** O filtro só enxerga o que já foi carregado.
- **Layout.** Trocar o cálculo próprio de tamanhos por `LayoutBuilder` e migrar para Material 3.
- **CI.** Rodar análise e testes a cada push.

## Como rodar

Testado com Flutter 3.47.7.

```bash
git clone https://github.com/dimasmikael/desafio_rick_and_morty.git
cd desafio_rick_and_morty
flutter pub get
flutter test
flutter run
```

## Autor

Dimas Mikael · [LinkedIn](https://www.linkedin.com/in/dimasmikaelsouza)
