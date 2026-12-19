# 📘 Minhas anotações de CSS

## 1. Position

Controla como um elemento será posicionado na página.

- `static`: posição normal, padrão do navegador.
- `relative`: permite ajustar o elemento em relação à sua posição original.
- `absolute`: posiciona o elemento em relação ao ancestral posicionado mais próximo.
- `fixed`: mantém o elemento fixo na tela, mesmo durante a rolagem.
- `sticky`: permite que o elemento fique preso durante a rolagem.

### Exemplo que usei no cabeçalho:

```css
.topo {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
}
```

## 2. Linear-gradient()

Cria um degradê, fazendo uma cor passar gradualmente para outra.

Exemplo:

```css
background-image: linear-gradient(to right, blue, black);
```

- `to right`: direção da esquerda para a direita.
- `to bottom`: direção de cima para baixo.
- `transparent`: deixa transparente.
- `black`: cor preta.

## 3. Mask-image

É uma propriedade que controla quais partes de um elemento ficam visíveis ou transparentes.

Pode criar um efeito em que as bordas de uma imagem desaparecem gradualmente.

Exemplo:

```css
mask-image: linear-gradient(to right, transparent, black, black, transparent);
```

## 4. -webkit-mask-image

É uma versão com prefixo da propriedade `mask-image`, usada para compatibilidade com determinados navegadores.

**Ainda preciso testar e entender melhor essa propriedade.**

## 5. Max-width

Define a largura máxima que um elemento pode atingir.

Exemplo:

```css
img {
    max-width: 100%;
}
```

Ajuda a impedir que uma imagem ultrapasse a largura do espaço disponível.

---

**Objetivo:** continuar adicionando propriedades conforme eu aprender e testar no meu portfólio.