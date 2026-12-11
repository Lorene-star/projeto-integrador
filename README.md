# Projeto Integrador — Página de Cadastro (protótipo independente)

Reprodução da página de cadastro a partir do mockup fornecido, em **HTML, CSS e JavaScript puro**, sem dependências ou frameworks.

## Como executar

1. Abra `cadastro-projeto-integrador` no VS Code.
2. Com a extensão **Live Server**, clique com o botão direito em `index.html` e selecione **Open with Live Server**.
3. Teste o formulário. Ele valida nome, e-mail, curso, senha, confirmação e os dois botões de mostrar/ocultar senha.

Também pode abrir `index.html` diretamente no navegador; para maior compatibilidade com os ícones SVG, prefira Live Server.

## Arquivos

- `index.html`: estrutura da página.
- `css/style.css`: cores, cabeçalho, cartões, campos, rodapé e responsividade.
- `js/cadastro.js`: validação e interações.
- `assets/imagens/laptop-portfolio.png`: imagem transparente de referência fornecida em conversa anterior.
- `assets/logo/logo-projeto-integrador.svg`: **aproximação em SVG**, não logo institucional oficial.
- `assets/icones/icones.svg`: **ícones SVG locais substitutos**, com traços visuais semelhantes aos da referência. Não são downloads do Flaticon; substituir por ícones Flaticon licenciados e adicionar atribuição, conforme licença, quando a equipe fornecer os arquivos.

## Personalização

- Paleta de cores: variáveis no início de `css/style.css` (`:root`).
- Lista ilustrativa de cursos: constante `CURSOS` no início de `js/cadastro.js`.
- Imagem do notebook: `assets/imagens/laptop-portfolio.png`.

## Integração futura com backend

O site é um **protótipo de interface**. Não cria contas, não armazena credenciais e não simula autenticação real. Na ausência de uma API configurada, apenas valida os dados e informa que o cadastro depende do servidor. A senha não é gravada no navegador.

Quando a dupla responsável entregar um endpoint real autorizado, ajuste a integração (preferencialmente depois de revisar contrato de API, proteção CSRF, autenticação, validação e armazenamento seguro de senhas do lado servidor). Antes de carregar `js/cadastro.js`, é possível definir `window.PROJETO_INTEGRADOR_API_CADASTRO` com a URL real. **Não invente uma URL nem inclua credenciais no código-fonte.**

Menu, links do rodapé e redes sociais são controles de demonstração que exibem mensagem informativa até a integração das páginas reais.

## Observação sobre fidelidade

A estrutura, texto, cores e proporções foram aproximados do mockup de referência. A aparência pode variar conforme fonte e dimensões da tela. A referência mostra uma página hipotética, não um domínio hospedado ou uma implementação real.
