# Juntos à Mesa

> Alimentos que sobram, nutrindo vidas que precisam.

Plataforma web que conecta **estabelecimentos** (padarias, mercados, restaurantes) com excedentes de alimentos a **ONGs** que atendem pessoas em situação de insegurança alimentar.

Projeto Integrador de Desenvolvimento de Sistemas Web — PUC Campinas.

## Autores

- Miguel Cambuy Ribeiro (RA 26000982)
- Gabriel Panini Cruvinel de Oliveira Filho (RA 26898268)
- Caio Marques Camargo (RA 26007826)

## Como funciona

1. A empresa cadastra a doação (nome, quantidade, validade, categoria, foto e se é urgente).
2. A ONG visualiza os alimentos disponíveis e filtra por categoria, urgência ou busca.
3. A ONG agenda a retirada: o site abre o WhatsApp da empresa com uma mensagem pré-preenchida.
4. A doação passa a constar como **retirada agendada** e sai da lista das demais ONGs.

## Tecnologias

- HTML5, CSS3 e JavaScript puros (sem frameworks e sem bibliotecas)
- `localStorage` para persistência dos dados (não há back-end)
- Fontes Fraunces e Inter (Google Fonts)

## Como executar

Não é preciso instalar nada.

1. Baixe ou clone o projeto.
2. Abra o arquivo `index.html` no navegador (clique duplo ou arraste para a janela).
3. Para a demonstração, use o botão **Gerar dados de teste** para preencher a página inicial.

## Estrutura de arquivos

| Arquivo | Papel |
|---|---|
| `index.html` | Estrutura e conteúdo: as quatro telas, formulários, botões e modais |
| `style.css` | Aparência: paleta, layout (Flexbox e Grid), responsividade e animações |
| `script.js` | Comportamento: navegação, validação, armazenamento, painéis e WhatsApp |

## Arquitetura

O site é uma página só (SPA simples). O HTML tem quatro blocos com a classe `tela`:

- `tela-inicio`: página inicial
- `tela-auth`: login, cadastro e redefinição de senha
- `tela-ong`: painel da ONG
- `tela-empresa`: painel da empresa

Só uma tela fica visível por vez. A função `mostrarTela()` alterna o atributo `hidden`.

O fluxo central do código é um ciclo: **dados no localStorage → funções "renderizar" montam o HTML → o usuário clica → o JavaScript altera os dados e renderiza de novo.**

### Dados no localStorage

| Chave | O que guarda |
|---|---|
| `jm_usuarios` | Lista de contas: tipo (`ong` ou `doador`), nome, CNPJ, responsável, telefone, bairro, e-mail e senha |
| `jm_doacoes` | Lista de doações: id, dono, bairro, nome, quantidade, unidade, validade, categoria, urgente, `agendadoPor` e foto |
| `jm_sessao` | Apenas o e-mail de quem está logado |

Como o `localStorage` só aceita texto, os objetos são gravados com `JSON.stringify` e lidos com `JSON.parse`.

## Destaques técnicos

**HTML**
- Semântica (`header`, `nav`, `main`, `footer`, listas) e um `h1` por tela
- Acessibilidade: `aria-label`, `aria-expanded`, `aria-invalid`, `aria-describedby`, `aria-live`, `role="alert"` e link "Ir para o conteúdo"
- `script` com `defer` e formulários com `novalidate` (validação feita em JavaScript)

**CSS**
- Mobile-first, com breakpoints em 640px e 960px
- Variáveis CSS e paleta 60-30-10 (creme, verde-musgo e laranja)
- Flexbox e Grid, incluindo grade responsiva com `repeat(auto-fill, minmax(...))`
- Tamanhos fluidos com `clamp()`
- `:focus-visible` e `prefers-reduced-motion` para acessibilidade
- Logo recortada com `object-view-box`

**JavaScript**
- Validação de cadastro em tempo real, com regras separadas da interface
- Medidor de força da senha (fraca, média ou forte)
- Delegação de eventos para botões criados dinamicamente
- `escapar()` para evitar XSS ao montar HTML com texto do usuário
- `debounce` na busca, `async/await` na janela de confirmação
- Foto reduzida em `<canvas>` (máx. 600px, JPEG 0,7) para caber no `localStorage`
- Link do WhatsApp (`wa.me`) com mensagem pré-preenchida via `encodeURIComponent`
- Gerador de dados de teste com semente fixa (mesmos dados a cada clique)

## Limitações conhecidas

- **Sem back-end:** os dados existem só no navegador onde foram criados; uma ONG em outro computador não vê as doações.
- **Segurança:** a senha fica em texto simples no `localStorage` e o login é validado no navegador. Em um sistema real, a senha seria enviada a um servidor e guardada como hash.
- **Confirmação da retirada:** a doação vira "agendada" quando a ONG segue para o WhatsApp; a empresa não confirma a retirada.
- **Mapa:** apenas visual (HTML/CSS), sem busca nem pinos.
- **Armazenamento:** o `localStorage` tem limite de cerca de 5 MB.
- **CNPJ:** valida apenas a quantidade de dígitos, não o dígito verificador.

## Próximos passos

- Back-end e banco de dados reais
- Autenticação segura (hash de senha)
- Botão para a empresa confirmar a retirada
- Mapa interativo com localização das doações
