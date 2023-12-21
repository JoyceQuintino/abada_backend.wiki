# Rotas

As principais rotas de nossa API estão definidas abaixo, divididas pelo tipo de operação realizada, como por exemplo as rotas de chaveamento, são rotas relacionadas a parte de chaveamento e geração de partidas.

## Sumário
1. [Competidores](#Competidores)
2. [Chaveamento](#Chaveamento)
3. [Avaliação](#Avaliação)
4. [Inserção](#Inserção)
5. [Jogo](#Jogo)
6. [Jurado](#Jurado)
7. [Pontuacao](#Pontuacao)

## Competidores
### GET /competidores/get_all
## Chaveamento
### GET /qualifiers
### GET /semifinals
### GET /finals
## Avaliação
### GET /insert_graduacao
### GET /get_all_graduacoes
## Inserção
### GET /insert_data
### GET /insert_modalidade
### GET /insert_categorias
## Jogo
## Jurado
### GET /insert_jurado
## Pontuacao
### POST /fechar_jogo
**Parâmetros**
- `pontuacoes`: Lista com os valores dos competidores e do jogo, no formato `[valor_competidor_1, valor_competidor_2, jogo]`;
- `id_jogo`: Id do jogo criado;
- `id_jurado`: Id do jurado que realizou a avaliação.

**Exemplo JSON**
```json
{
  "pontuacoes": [0, 0, 0],
  "id_jogo": "cd48b3af-ffd2-41e3-8b18-fde45044dc04",
  "id_jurado": "b365b235-987a-4256-bc5d-0c266d38de2a"
}
```
