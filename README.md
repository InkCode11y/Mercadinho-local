# Webserviço para Mercadinho de Bairro — UX/UI Design e Heurísticas de Nielsen

Projeto avaliativo da disciplina de **UX | UI Design** (2º período de Sistemas para Internet — UNI-CET), focado em resolver problemas cotidianos de um mercadinho de bairro por meio de ideação, levantamento de requisitos, arquitetura da informação, desenvolvimento funcional no **Base44** e aplicação prática das **10 Heurísticas de Usabilidade de Jakob Nielsen**.

## Links e Artefatos do Projeto

* **Aplicação Web (Base44):** [Acessar Base44](https://app.base44.com/apps/6b155e299a9463b2550e92ab/editor/preview)
* **Ideação (IdeaMap):** [Acessar IdeaMap](https://ideamap.ai/join/qyqx4we9ycmsuva)
* **Protótipo / Arquitetura (Figma):** [Acessar Figma](https://www.figma.com/board/sWkafZv1UXtDJoPaXLiO0H/Sem-t%C3%ADtulo?node-id=0-1&t=LOL3QGyxgfM2J7s8-1)
* **Wireframe / Fluxos (Miro):** [Acessar Miro (Wireframe)](https://miro.com/welcomeonboard/dndCVFF0WDJGVTNvNEd2WmQ2V1FVclNKcUQrYjd4MG1RcmlRT0t2dWNZRi8xaThpU2d3Q2F6TE1RZ3lpRzk2OFMwNWlQeXN4aXRURzl1aUtiVWQzVERNb2VxZllucTU4VGxzdEFIaXBCU2t6ZWNlZllrVGlVNGRmb1FZS0hVVG5BS2NFMDFkcUNFSnM0d3FEN050ekl3PT0hdjE=?share_link_id=790272633753)
* **Diagramação e Sitemap (Miro):** [Acessar Miro (Fluxos)](https://miro.com/welcomeonboard/REJKUllYVkE1ZzBtUzdlWWZ6QjFaelhtWjV0eVZxSDR3NThVaW5tc2Y4ckxobzl6Qldta08wWWtLaU5WaFhoQzdqZWFtSGZIeThBRUpyT1hTZi9HWnpNb2VxZllucTU4VGxzdEFIaXBCU25laVUxeTBwbHp2M2JNdFdlRHptdEhNakdSWkpBejJWRjJhRnhhb1UwcS9BPT0hdjE=?share_link_id=694954953476)

---

## Fase 1 — Ideação e Descoberta (IdeaMap)

Mercadinhos de bairro frequentemente enfrentam baixa visibilidade online de ofertas e estoque, atendimento disperso em mensagens avulsas e dificuldade para atualizar preços e disponibilidades com rapidez no dia a dia.

A proposta do webserviço é oferecer uma vitrine simples e responsiva para que moradores consultem promoções e disponibilidade (*Disponível*, *Últimas unidades* ou *Em falta*) antes de ir ao local ou pedir entrega, enquanto o comerciante gerencia produtos, ofertas, estoque e pedidos com agilidade.

---

## Fase 2 — Mapeamento de Requisitos

### Requisitos Funcionais (RF)

* **RF01 — Vitrine de Produtos e Estoque:** Exibir os produtos cadastrados com nome, foto, categoria, preço e indicador visual claro de disponibilidade (*Disponível*, *Últimas unidades* ou *Em falta*).
* **RF02 — Destaque de Promoções do Dia:** Apresentar seção ou filtro específico para ofertas do dia, destacando o preço promocional em comparação ao valor original.
* **RF03 — Busca e Filtragem Rápida:** Permitir busca por nome e filtro por categorias do dia a dia (*Mercearia*, *Bebidas*, *Limpeza*, *Hortifrúti*, *Padaria*) ou por status de estoque e promoção.
* **RF04 — Solicitação de Reserva ou Entrega:** Permitir selecionar itens disponíveis e enviar pedido rápido com nome, telefone com máscara, opção de recebimento (*Retirar no mercadinho* ou *Entrega no bairro*) e endereço quando aplicável.
* **RF05 — Acompanhamento e Cancelamento Simples:** Permitir consultar o status da solicitação (*Recebido*, *Em separação*, *Pronto para retirada / Saiu para entrega*) e editar ou cancelar antes do início da separação.
* **RF06 — Painel Administrativo do Comerciante:** Disponibilizar área simples para cadastrar, editar e excluir produtos (com confirmação antes de remover) e atualizar rapidamente preços, ofertas e status de estoque.
* **RF07 — Gestão de Pedidos Recebidos:** Exibir a lista de solicitações do dia para o comerciante, permitindo atualizar o estágio do pedido com poucos cliques.

### Requisitos Não Funcionais (RNF)

* **RNF01 — Responsividade (Mobile-First):** Adaptação fluida a smartphones, tablets e desktops, priorizando o acesso mobile dos moradores.
* **RNF02 — Usabilidade e Minimalismo:** Linguagem simples do comércio de bairro, hierarquia visual clara e fluxo direto com poucos cliques.
* **RNF03 — Feedback Visual Imediato:** Retorno visual claro e em tempo real para filtros, cadastros, alterações de estoque/status, envio ou cancelamento de pedidos e validações de formulário.
* **RNF04 — Acessibilidade e Contraste:** Tipografia legível, rótulos visíveis nos campos e contraste adequado entre textos, botões e indicadores de estoque.
* **RNF05 — Desempenho e Carregamento Rápido:** Páginas e consultas leves para funcionar bem em conexões móveis comuns do bairro.
* **RNF06 — Consistência Visual:** Padrões uniformes de cores, botões, tipografia, ícones e indicadores entre a visão do morador e o painel do comerciante.

---

## Fase 3 — Arquitetura da Aplicação (Figma / Miro)

A aplicação é dividida em dois módulos principais:

* **Módulo Público (Morador):** Vitrine, promoções do dia, busca e filtros por categoria/estoque, detalhe rápido do produto, reserva ou entrega, acompanhamento de pedido e ajuda.
* **Módulo Administrativo (Comerciante):** Acesso do comerciante, painel do mercadinho, gestão de produtos/estoque/promoções, cadastro/edição/exclusão de itens e controle dos pedidos do dia.

### Sitemap

```text
[1.0 Página Inicial — Vitrine do Mercadinho]
 ├── 1.1 Destaques: Promoções do Dia (Filtro rápido)
 ├── 1.2 Catálogo Completo (Busca + Filtro por Categoria e Status de Estoque)
 ├── 1.3 Detalhe Rápido do Produto (Modal/Card com preço, estoque e adicionar)
 ├── 1.4 Minha Reserva / Pedido (Revisão de itens, Retirada ou Entrega, dados do cliente)
 ├── 1.5 Acompanhar Pedido (Consulta por telefone/código + cancelar/editar antes do preparo)
 └── 1.6 Ajuda / Informações do Mercadinho (Horários, endereço, regras de entrega e dicas)

[2.0 Acesso do Comerciante — Login Simples]
 └── 2.1 Painel do Mercadinho (Dashboard)
      ├── 2.1.1 Gerenciar Produtos e Estoque (Disponível / Últimas unidades / Em falta + Promoção)
      ├── 2.1.2 Cadastrar / Editar Produto (Formulário com validação e confirmação ao excluir)
      └── 2.1.3 Pedidos do Dia (Atualização de status: Recebido → Em separação → Pronto/Saiu)
