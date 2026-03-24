#  Navegação com Parâmetros (Checkpoint 1)

## 1. Objetivo
O projeto tem como objetivo demonstrar a implementação de navegação entre telas em um aplicativo Android utilizando Jetpack Compose Navigation. A proposta da prova é aplicar, na prática, o uso de parâmetros obrigatórios e opcionais, permitindo a troca de informações entre telas de forma estruturada e funcional.

## 2. Passagem de parâmetros obrigatórios na tela de Perfil
Nesta etapa, foi implementada a navegação para a tela de Perfil utilizando um parâmetro obrigatório.

- O parâmetro é definido diretamente na rota como um segmento fixo (ex: `{nome}`).
- A navegação exige que um valor seja enviado para que o destino seja alcançado.
- O valor enviado é recuperado na tela de destino através do `backStackEntry.arguments`.

## 3. Passagem de parâmetros opcionais na tela de Pedidos
Para a tela de Pedidos, a navegação foi configurada para aceitar parâmetros opcionais.

- Diferente dos obrigatórios, esses parâmetros permitem que a tela funcione mesmo se nenhum valor for passado.
- A rota utiliza a sintaxe de query strings para identificar o dado opcional.
- Foi definido um valor padrão no código para garantir a estabilidade caso o parâmetro esteja ausente.

## 4. Inserindo valor ao parâmetro opcional na tela de Pedidos
Foi realizada a demonstração de como inserir e enviar valores personalizados para os parâmetros opcionais.

- Esta funcionalidade permite que o usuário aplique filtros ou estados específicos na tela de pedidos de forma dinâmica.
- A implementação garante que, quando um valor é inserido, ele substitui o valor padrão configurado anteriormente.

## 5. Passagem de múltiplos parâmetros
Por fim, implementei a passagem de mais de uma informação simultaneamente entre as telas.

- Os parâmetros são organizados na definição da rota em sequência.
- Cada informação é recuperada de forma individual no destino, permitindo fluxos de dados mais complexos.
- A implementação respeita a tipagem e a ordem dos dados para assegurar que a navegação seja coerente.