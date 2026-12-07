# meus-links
# projetos
[Figma](https://www.figma.com/board/sWkafZv1UXtDJoPaXLiO0H/Sem-t%C3%ADtulo?node-id=0-1&t=LOL3QGyxgfM2J7s8-1)
[Ideamap](https://ideamap.ai/join/qyqx4we9ycmsuva)
[Figma](https://www.figma.com/board/huA1EdqDvNUPwrfuIwRFe2/Sem-t%C3%ADtulo?t=LOL3QGyxgfM2J7s8-1)
[miro](https://miro.com/welcomeonboard/REJKUllYVkE1ZzBtUzdlWWZ6QjFaelhtWjV0eVZxSDR3NThVaW5tc2Y4ckxobzl6Qldta08wWWtLaU5WaFhoQzdqZWFtSGZIeThBRUpyT1hTZi9HWnpNb2VxZllucTU4VGxzdEFIaXBCU25laVUxeTBwbHp2M2JNdFdlRHptdEhNakdSWkpBejJWRjJhRnhhb1UwcS9BPT0hdjE=?share_link_id=694954953476)
[Base44](https://app.base44.com/apps/6b155e299a9463b2550e92ab/editor/preview)
## Fase 2 — Mapeamento de Requisitos
### Requisitos Funcionais (RF)

* **RF01 — Vitrine de Produtos e Estoque:** Exibir a lista de produtos cadastrados no mercadinho com nome, foto, categoria, preço e indicador visual claro do status de disponibilidade (*Disponível*, *Últimas unidades* ou *Em falta*).
* **RF02 — Destaque de Promoções do Dia:** Apresentar uma seção ou filtro específico para produtos em oferta, mostrando o preço promocional em destaque e a comparação com o valor original.
* **RF03 — Busca e Filtragem Rápida:** Permitir que o morador pesquise itens pelo nome e filtre por categorias do dia a dia (ex.: *Mercearia*, *Bebidas*, *Limpeza*, *Hortifrúti*, *Padaria*) ou por status de estoque/promoção.
* **RF04 — Solicitação de Reserva ou Entrega:** Possibilitar que o cliente selecione itens disponíveis e envie um pedido rápido informando nome, telefone com máscara, opção de recebimento (*Retirar no mercadinho* ou *Entrega no bairro*) e endereço, quando aplicável.
* **RF05 — Acompanhamento Simples do Pedido:** Permitir que o cliente consulte o andamento da sua solicitação (ex.: *Recebido*, *Em separação*, *Pronto para retirada / Saiu para entrega*) e tenha opção clara para cancelar ou editar antes da finalização.
* **RF06 — Painel Administrativo do Comerciante:** Disponibilizar uma área simples para o dono ou atendente cadastrar, editar e excluir produtos (com confirmação de segurança antes de remover), além de atualizar rapidamente preços, ofertas e status de estoque.
* **RF07 — Gestão de Pedidos Recebidos:** Exibir para o comerciante a lista de solicitações feitas pelos moradores, permitindo alterar o status do pedido com um clique.

### Requisitos Não Funcionais (RNF)

* **RNF01 — Responsividade (Mobile-First):** A interface deve se adaptar perfeitamente a telas de smartphones, tablets e desktops, priorizando o acesso rápido pelo celular dos moradores.
* **RNF02 — Usabilidade e Minimalismo:** O layout deve apresentar hierarquia visual clara, linguagem simples e cotidiana do comércio de bairro (sem termos técnicos) e fluxo enxuto com poucos cliques para consultar itens ou fazer pedidos.
* **RNF03 — Feedback Visual Imediato:** Todas as ações do usuário (salvar produto, filtrar, enviar pedido, excluir item ou preencher campos incorretos) devem exibir retornos visuais claros e mensagens explicativas em tempo real.
* **RNF04 — Acessibilidade e Contraste:** A aplicação deve utilizar tipografia legível, rótulos visíveis nos campos e contraste adequado entre textos, botões e indicadores de estoque.
* **RNF05 — Desempenho e Carregamento Rápido:** As páginas e consultas de produtos devem carregar rapidamente mesmo em conexões móveis comuns do bairro.
* **RNF06 — Consistência Visual:** Botões, cores de status, ícones e padrões de navegação devem manter uniformidade entre a área do cliente e o painel do comerciante.

* Sitemap (Hierarquia de Páginas)

* [1.0 Página Inicial — Vitrine do Mercadinho]
 ├── 1.1 Destaques: Promoções do Dia (Filtro rápido)
 ├── 1.2 Catálogo Completo (Busca + Filtro por Categoria e Status de Estoque)
 ├── 1.3 Detalhe Rápido do Produto (Modal/Card expandido com preço, estoque e botão adicionar)
 ├── 1.4 Minha Reserva / Pedido (Revisão de itens, escolha Retirada ou Entrega, dados do cliente)
 ├── 1.5 Acompanhar Pedido (Consulta por telefone ou código + opção de cancelar/editar antes do preparo)
 └── 1.6 Ajuda / Informações do Mercadinho (Horário de funcionamento, endereço, regras de entrega e dicas)

[2.0 Acesso do Comerciante — Login Simples]
 └── 2.1 Painel do Mercadinho (Dashboard)
      ├── 2.1.1 Gerenciar Produtos e Estoque (Lista com troca rápida: Disponível / Últimas unidades / Em falta + Ativar Promoção)
      ├── 2.1.2 Cadastrar / Editar Produto (Formulário com validação e confirmação antes de excluir)
      └── 2.1.3 Pedidos do Dia (Lista de reservas/entregas com atualização de status: Recebido → Em separação → Pronto/Saiu)

      ## Fase 3 — Arquitetura da Aplicação (Figma)

### Módulos da Aplicação
* **Módulo Público (Morador):** Vitrine com ofertas do dia, busca e filtros por categoria/estoque, solicitação simplificada de reserva ou entrega e acompanhamento do status do pedido.
* **Módulo Administrativo (Comerciante):** Painel de controle para cadastro/edição de itens, alternância rápida de status de estoque e promoções, e gerenciamento da fila de pedidos.

### Sitemap e User Flow
* **Link do board (Miro / Figma):**(https://miro.com/welcomeonboard/REJKUllYVkE1ZzBtUzdlWWZ6QjFaelhtWjV0eVZxSDR3NThVaW5tc2Y4ckxobzl6Qldta08wWWtLaU5WaFhoQzdqZWFtSGZIeThBRUpyT1hTZi9HWnpNb2VxZllucTU4VGxzdEFIaXBCU25laVUxeTBwbHp2M2JNdFdlRHptdEhNakdSWkpBejJWRjJhRnhhb1UwcS9BPT0hdjE=?share_link_id=694954953476)
  ## Fase 4 — Desenvolvimento no Base44 e Checklist das 10 Heurísticas de Nielsen

A aplicação web foi desenvolvida no **Base44** com layout responsivo, foco em clareza visual e aplicação prática das 10 Heurísticas de Usabilidade de Jakob Nielsen:

* **URL temporária do Base44:** [Inserir URL gerada no Base44 aqui]

### Checklist das 10 Heurísticas de Nielsen Aplicadas
1. **Visibilidade do status do sistema:** Feedback visual imediato ao salvar/excluir itens, enviar pedidos, alterar disponibilidade e acompanhar o andamento (*Recebido* → *Em separação* → *Pronto/Saiu*).
2. **Correspondência com o mundo real:** Linguagem direta do comércio de bairro (*Retirar no mercadinho*, *Entrega no bairro*, *Em falta*, *Promoções do dia*).
3. **Controle e liberdade do usuário:** Opções claras de voltar, cancelar ações, ajustar quantidades antes do envio e cancelar pedidos antes da separação.
4. **Consistência e padrões:** Uniformidade de cores, botões, tipografia e indicadores de status entre a vitrine do morador e o painel do comerciante.
5. **Prevenção de erros:** Validação de campos obrigatórios, máscara de telefone, bloqueio de adição de produtos *Em falta* e confirmação antes de excluir registros.
6. **Reconhecimento em vez de memorização:** Filtros visíveis, etiquetas claras de estoque/promoção e resumo do pedido acessível durante a navegação.
7. **Flexibilidade e eficiência de uso:** Acesso rápido às promoções do dia e atualização ágil de estoque e status de pedidos em poucos cliques.
8. **Estética e design minimalista:** Layout limpo, com hierarquia visual clara e foco nas informações essenciais para consulta e pedido.
9. **Reconhecer, diagnosticar e recuperar erros:** Mensagens de validação claras e objetivas indicando como corrigir campos incompletos ou inválidos.
10. **Ajuda e documentação:** Dicas de preenchimento nos campos e seção/modal de ajuda rápida sobre como usar o catálogo e acompanhar pedidos.

Resumindo o projeto do curso:


# Webserviço para Mercadinho de Bairro — UX/UI Design e Heurísticas de Nielsen

Projeto avaliativo da disciplina de **UX | UI Design** (2º período de Sistemas para Internet — UNI-CET), desenvolvido com foco na resolução de um problema real de um comércio local de bairro por meio de ideação, levantamento de requisitos, arquitetura da informação, prototipação/desenvolvimento funcional no **Base44** e aplicação prática das **10 Heurísticas de Jakob Nielsen**.

## Links e Entregas do Projeto
* **Aplicação Online (Base44):** [Base44](https://app.base44.com/apps/6b155e299a9463b2550e92ab/editor/preview)
* **Arquitetura da Informação (Figma / Miro):** [Figma](https://www.figma.com/board/sWkafZv1UXtDJoPaXLiO0H/Sem-t%C3%ADtulo?node-id=0-1&t=LOL3QGyxgfM2J7s8-1)
* [Figma](https://www.figma.com/board/huA1EdqDvNUPwrfuIwRFe2/Sem-t%C3%ADtulo?t=LOL3QGyxgfM2J7s8-1)

---

## Fase 1 — Ideação e Descoberta (IdeaMap)

Mercadinhos pequenos de bairro costumam lidar com falta de visibilidade online sobre produtos em promoção e disponibilidade em estoque, além de atendimento manual por mensagens avulsas e dificuldade de atualizar ofertas rapidamente no dia a dia.

A proposta do webserviço é oferecer uma vitrine simples e responsiva onde o morador consulta promoções do dia e o status de estoque (*Disponível*, *Últimas unidades* ou *Em falta*) antes de sair de casa, faz solicitações rápidas de reserva ou entrega e acompanha o pedido, enquanto o comerciante atualiza preços, estoque e status de pedidos com praticidade.


---

## Fase 2 — Mapeamento de Requisitos

### Requisitos Funcionais (RF)
* **RF01 — Vitrine de Produtos e Estoque:** Exibir produtos com nome, categoria, preço e indicador visual claro de disponibilidade (*Disponível*, *Últimas unidades* e *Em falta*).
* **RF02 — Destaque de Promoções do Dia:** Destacar ofertas ativas com preço promocional e comparação com o valor original.
* **RF03 — Busca e Filtragem Rápida:** Permitir busca por nome e filtro por categoria (*Mercearia*, *Bebidas*, *Limpeza*, *Hortifrúti*, *Padaria*) e disponibilidade/promoção.
* **RF04 — Solicitação de Reserva ou Entrega:** Permitir selecionar itens disponíveis, escolher entre retirada no local ou entrega no bairro, preencher dados básicos com máscara e validação e enviar o pedido.
* **RF05 — Acompanhamento e Cancelamento Simples:** Permitir consultar o status do pedido (*Recebido*, *Em separação*, *Pronto para retirada / Saiu para entrega*) e cancelar antes do início da separação.
* **RF06 — Painel Administrativo do Comerciante:** Permitir cadastrar, editar e excluir produtos (com confirmação antes de excluir), além de alternar rapidamente status de estoque e promoções.
* **RF07 — Gestão de Pedidos Recebidos:** Permitir visualizar os pedidos do dia e atualizar seus estágios de atendimento.

### Requisitos Não Funcionais (RNF)
* **RNF01 — Responsividade (Mobile-First):** Adaptação fluida a smartphones, tablets e desktops.
* **RNF02 — Usabilidade e Minimalismo:** Linguagem simples do comércio local, hierarquia visual clara e fluxo direto.
* **RNF03 — Feedback Visual Imediato:** Retorno visual instantâneo em filtros, cadastros, alterações de estoque/status, envio/cancelamento de pedidos e validações.
* **RNF04 — Acessibilidade e Contraste:** Tipografia legível, rótulos visíveis e bom contraste entre textos, botões e indicadores de status.
* **RNF05 — Desempenho:** Carregamento leve e rápido para uso cotidiano.
* **RNF06 — Consistência Visual:** Padrões uniformes de cores, tipografia, ícones, botões e componentes em toda a aplicação.

---

## Fase 3 — Arquitetura da Aplicação (Figma / Miro)

A arquitetura organiza a aplicação em dois módulos principais:
* **Módulo do Morador:** Vitrine, Promoções do Dia, Catálogo com busca/filtros, Detalhe do Produto, Reserva/Entrega, Acompanhamento de Pedido e Ajuda.
* **Módulo do Comerciante:** Painel do Mercadinho, Gerenciar Produtos e Estoque/Promoções, Cadastrar/Editar/Excluir Produto e Pedidos do Dia.

---

## Fase 4 — Desenvolvimento no Base44 e Heurísticas de Nielsen

A aplicação funcional foi construída no **Base44** aplicando as 10 Heurísticas de Usabilidade de Jakob Nielsen:
1. **Visibilidade do status do sistema:** Avisos visuais imediatos ao salvar/excluir itens, alterar estoque/promoções ou enviar/cancelar pedidos, além do rastreador de etapas do pedido.
2. **Correspondência com o mundo real:** Uso de termos cotidianos do mercadinho (*Retirar no mercadinho*, *Entrega no bairro*, *Em falta*, *Promoções do dia*).
3. **Controle e liberdade do usuário:** Opções claras de voltar, cancelar ações, ajustar quantidades e cancelar pedidos antes da separação.
4. **Consistência e padrões:** Cores, botões, tipografia e badges padronizados entre a visão do morador e o painel do comerciante.
5. **Prevenção de erros:** Validação de campos obrigatórios, máscara de telefone, bloqueio de item *Em falta* e confirmação antes de excluir produtos.
6. **Reconhecimento em vez de memorização:** Categorias, filtros, indicadores de estoque e resumo do pedido visíveis na interface.
7. **Flexibilidade e eficiência de uso:** Filtros rápidos de promoção/estoque e alteração ágil de status de itens e pedidos em poucos cliques.
8. **Estética e design minimalista:** Layout limpo, sem excessos visuais, destacando apenas o necessário para cada tarefa.
9. **Reconhecer, diagnosticar e recuperar erros:** Mensagens de erro claras e orientativas para corrigir entradas inválidas ou incompletas.
10. **Ajuda e documentação:** Dicas de preenchimento nos campos e seção de ajuda rápida explicando o funcionamento do sistema.

---

## Fase 5 — Organização do Repositório e Apresentação

* **Código e artefatos:** Estruturados no repositório com imagens em `docs/` e documentação consolidada neste `README.md`.
* **Colaboração:** Professor adicionado como colaborador no repositório do GitHub conforme as regras da atividade.
