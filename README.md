# 🎶 MistSamba

Aplicação web front-end para gerenciamento e visualização de compromissos e eventos, com interface escura, modais interativos para criação/edição e confirmação de exclusão, além de integração com API para listagem e persistência dos eventos.

🔗 **Acesse o projeto online:** [https://mistsamba.onrender.com](https://mistsamba.onrender.com)

---

## 🚀 Tecnologias Utilizadas

* **HTML5:** Estrutura semântica da página e formulários.
* **Tailwind CSS (v4 via CDN):** Estilização responsiva (Mobile-First), tema escuro e layout com Flexbox.
* **CSS3 (`index.css`):** Ajustes e estilos complementares.
* **JavaScript (`index.js`):** Manipulação do DOM, controle de modais, consumo da API e renderização dinâmica da lista de eventos.
* **Boxicons & Google Fonts:** Ícones vetoriais e tipografia *Inter*.

---

## ✨ Funcionalidades

* **Cabeçalho Fixo:** Identidade visual do *MistSamba* e botão **+ Novo Evento** para abertura rápida do modal.
* **Listagem de Compromissos Agendados:** Container dinâmico (`#listaEventos`) populado via JavaScript com os eventos cadastrados.
* **Modal de Evento (`#modalEvento`):** Formulário com campos para *Nome do Evento*, *Local*, *Data*, *Horário de Início* e *Horário do Fim*.
* **Modal de Confirmação de Exclusão (`#modalDeletar`):** Diálogo de confirmação antes de remover um compromisso.

---
