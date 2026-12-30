# Testes de API com Bruno – PetStore

Testes da API pública **PetStore** (https://petstore.swagger.io) com **Bruno** e **JavaScript**. O fluxo simula a venda do gato **Bichento** para a cliente **Hermione Granger**.

É a versão em Bruno do meu projeto em Postman: [projeto-conclusao-3-qa](https://github.com/MarcioGuerra1/projeto-conclusao-3-qa). As requisições 01 a 05 vieram de lá. A 06 e a 07 foram acrescentadas aqui.

## O que é testado

| Requisição | Método | Testes |
|---|---|---|
| 01 – Cadastrar o gato Bichento | `POST /pet` | 4 |
| 02 – Cadastrar a usuária Hermione Granger | `POST /user` | 3 |
| 03 – Vender o Bichento | `POST /store/order` | 4 |
| 04 – Consultar o Bichento após a venda | `GET /pet/{petId}` | 4 |
| 05 – Consultar a ordem de venda | `GET /store/order/{orderId}` | 4 |
| 06 – Consultar animal que não existe | `GET /pet/{petId}` | 2 |
| 07 – Vender animal que não existe | `POST /store/order` | 2 |
| **Total** | | **23** |

Resultado da execução na API real em 30/12/2026, no Bruno 4.4.0: 7 de 7 requisições e 23 de 23 testes passaram.

## Pontos de atenção

- Os testes com o nome "Comportamento atual" registram o que a API faz hoje, não o que seria ideal em uma loja.
- A API é pública e os dados podem mudar. Execute as requisições em sequência, da 01 à 07.
- Os dados da cliente são fictícios.

## Postman e Bruno: o que observei

- Achei o Postman um pouco mais complexo. No Bruno, tudo me pareceu mais intuitivo.
- Era a primeira vez que eu usava o Bruno e achei bem fácil.
- Gostei da disposição da tela do Bruno: a resposta fica na lateral, ao lado da requisição.
- O único ponto que me atrapalhou foi a aba **Tests** da resposta: ela fica escondida nas setas (»), e é preciso abrir para conferir os resultados.
- No Bruno, gostei de poder rodar a collection inteira de uma vez.
- Com certeza usaria o Bruno em mais projetos.

## Como executar

No aplicativo: abra a pasta `collection` no Bruno e execute a collection inteira.

No terminal, com Node.js instalado:

```bash
npm install
npm test
```

Para gerar o relatório em HTML: `npm run relatorio`.

## Autor

Marcio Guerra – QA | Analista de Teste
