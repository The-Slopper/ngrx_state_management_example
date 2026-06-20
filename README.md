# Store de Usuários (NgRx)

Gerência de estado de usuários com NgRx em uma aplicação Angular.

## Metadados

| Campo | Valor |
|-------|-------|
| Linguagem | TypeScript |
| Biblioteca | NgRx (Store + Effects) |
| Versão | 1.0.0 |
| Licença | MIT |
| Responsável | Equipe de Frontend |

## Descrição

Define ações, reducer, um seletor, um effect que carrega usuários de uma API e um componente
que assina o estado.

## Estrutura

```
frontend/ngrx/
└── src/user.store.ts
```

## Conteúdo

- `carregar`, `adicionar` — ações
- `userReducer` — reducer
- `selectUsuarios` — seletor
- `UserEffects` — efeito de carregamento
- `UsersComponent` — componente de exemplo
