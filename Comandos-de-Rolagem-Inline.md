## O que são
Comandos inline são comandos que contém uma fórmula de rolagem e são formatados como `[[/roll 1d6]]`.

### Argumentos
Nesse sistema, é possível criar um comando de rolagem para usar um atributo com o comando `[[/roll 1d6 + @atr]]`, onde `atr` pode ser `poder`, `habilidade` ou `resistência`.

## Abrir a Janela de Atributo
Também é possível criar um comando para abrir a janela de rolagens com o comando `[[/rollAtr atr]]`. `/ra` também é um comando válido.

### Argumentos Adicionais
É possível adicionar mais argumentos para modificar a janela de rolagens:

- `bonus=X` onde X é o valor adicional ou subtraído.
- `maestria=X` onde X é o valor que irá causar um crítico (como maestria=5 irá gerar críticos em 5 ou 6).
- `semCrit` para rolagens onde não é possível rolar críticos.

Por exemplo, `[[/ra poder bonus=2 maestria=5]]` ou `[[/ra habilidade semCrit]]`.