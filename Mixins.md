# Mixins

Esta página possui o objetivo de auxiliar na explicação dos _mixins_ utilizados no projeto, com uso do pré-processador SASS.

## grid-area

Este _mixin_ tem o objetivo de auxiliar na criação de uma classe com o atributo _grid-area_ de mesmo nome, permitindo a inserção interna nesta classe criada.

```scss
@mixin grid-area($name) {
  .#{$name} {
    grid-area: #{$name};
    @content;
  }
}
```

### Exemplo

```scss
@include grid-area(teste) {
   padding: 10px;
}
```