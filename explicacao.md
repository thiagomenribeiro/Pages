# Tutorial Didático Bootstrap

## Objetivo

Explorar recursos do Bootstrap utilizando o máximo possível das classes prontas da framework,
evitando CSS personalizado e sem utilizar JavaScript próprio.

O único JavaScript presente é o arquivo oficial do Bootstrap necessário para:
- Navbar responsiva
- Dropdown
- Modal
- Carousel

---

# Recursos Trabalhados

## 1. Navbar Responsiva

Classes utilizadas:

- navbar
- navbar-expand-lg
- navbar-dark
- bg-primary
- fixed-top
- shadow

### Explicação

- navbar-expand-lg:
o menu fica expandido em telas grandes e vira menu hambúrguer em telas menores.

- fixed-top:
mantém o menu fixo no topo.

- ms-auto:
empurra os itens do menu para a direita.

---

# 2. Dropdown

Classes utilizadas:

- dropdown
- dropdown-toggle
- dropdown-menu
- dropdown-item

### Explicação

O dropdown cria submenus dentro da navbar.

---

# 3. Grid System

O Bootstrap utiliza um sistema de 12 colunas.

Exemplo:

- col-md-4
- col-md-6
- col-xl-3

### Explicação

- md = telas médias
- xl = telas grandes

A soma das colunas deve resultar em 12.

---

# 4. Breakpoints

## Principais tamanhos:

- sm → ≥ 576px
- md → ≥ 768px
- lg → ≥ 992px
- xl → ≥ 1200px

### Exemplo:

col-sm-12 col-md-6 col-xl-3

Significa:

- celular → 100%
- tablet → 50%
- desktop grande → 25%

---

# 5. Cards

Classes utilizadas:

- card
- card-body
- card-title
- card-text

### Explicação

Cards são componentes prontos para:
- produtos
- notícias
- perfis
- serviços

---

# 6. Carousel

Classes utilizadas:

- carousel
- carousel-inner
- carousel-item
- carousel-control-prev
- carousel-control-next

### Explicação

O carousel permite criar sliders e galerias.

---

# 7. Modal

Classes utilizadas:

- modal
- modal-dialog
- modal-content
- modal-header
- modal-body
- modal-footer

### Explicação

O modal cria uma janela flutuante sobre a página.

---

# 8. Parallax

Foi utilizado:

background-attachment: fixed

### Explicação

Cria sensação de profundidade ao manter a imagem fixa durante a rolagem.

---

# 9. Footer Fixo

Classe utilizada:

- fixed-bottom

### Explicação

Mantém o rodapé sempre visível na parte inferior da tela.

---

# Observações

Este exercício prioriza:

- uso de classes utilitárias do Bootstrap
- responsividade
- componentes prontos
- redução de CSS personalizado
- ausência de JavaScript próprio
