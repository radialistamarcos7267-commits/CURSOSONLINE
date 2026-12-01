Desenvolvemos a página inicial do projeto AMCURSOSONLINE (criado pela dupla Ani e Marcos) utilizando HTML5 para estruturar todo o conteúdo e conectando-o a uma folha de estilos externa (estilo.css) para cuidar da aparência visual.
O processo de construção foi dividido em etapas lógicas, utilizando tags semânticas para organizar cada parte do site:
1.	Configuração Inicial (<head>): Definimos a estrutura básica do documento em português (pt-BR), configuramos a codificação de caracteres (UTF-8) para exibir acentos corretamente, ajustamos a escala (viewport) para funcionar em diferentes telas e vinculamos o arquivo estilo.css.
2.	Cabeçalho (<header>): Criamos o topo do site apresentando a identidade da plataforma com o título principal (<h1>) AM-CURSOS-ONLINE e o slogan de incentivo aos estudos.
3.	Menu de Navegação (<nav>): Estruturamos uma lista (<ul>) com links (<a>) para permitir que o usuário navegue entre a página inicial, a área de cursos, as informações sobre a instituição e a tela de cadastro.
4.	Conteúdo Principal (<main>): Dividimos o corpo da página em três seções (<section>) principais:
o	Destaque: Uma chamada principal acompanhada de imagem ilustrativa (NOT 1.jpg), texto de boas-vindas e um botão de ação direcionando para os cursos.
o	Diferenciais: Uma lista destacando os benefícios de estudar conosco, como o custo-benefício, a flexibilidade do ensino EAD, o conteúdo prático e a emissão de certificado.
o	Catálogo e Valores: A apresentação do valor inicial acessível (a partir de R$ 450) e das áreas de formação oferecidas (Inglês, Administração, Técnico de Informática, Ciências Contábeis e Finanças).
5.	Rodapé (<footer>): Finalizamos a página com os créditos de desenvolvimento da dupla Ani Cristina Ferreira do Prado e Marcos Antonio Guirelli de Souza e o aviso de direitos autorais referente ao ano de 2026.






Cores (color, background-color)
O código define uma identidade visual bem marcante usando cores de fundo e cores para os textos:
•	Fundo Geral (body): Foi aplicado um roxo escuro (background-color: #3f2282) com o texto em um tom de verde-água/ciano (color: #1e8d80).
•	Cabeçalho (header): Usa um fundo vinho/grena (background-color: #7a1e47) e o texto das letras em branco (color: white).
•	Menu de Navegação (nav): O fundo do menu é azul (background-color: #2878C8). Os links começam com uma cor azul escura (color: rgb(15, 23, 138)) e mudam para amarelo (color: #F2B544) quando o mouse passa por cima (:hover).
•	Títulos Secundários (h2): Também ganharam a cor azul (color: #2878C8).
•	Seções de Destaque e Formulários (.destaque, form): Utilizam o fundo totalmente branco (background-color: white) para dar contraste.
•	Botão de Link (.botao-link): Tem o fundo azul (background-color: #2878C8) e texto branco (color: white).
•	Cartões (.cartao): Usam um fundo roxo/cor-de-vinho (background-color: rgb(110, 23, 110)).
•	Botão de Envio (button): Começa com o fundo azul (background-color: #2878C8) e texto verde (color: rgb(52, 109, 38)). Quando o mouse passa por cima (:hover), o fundo muda para um tom de verde-limão (background-color: #95ba1a).
•	Rodapé (footer): Usa um fundo azul escuro quase preto (background-color: #142B4A) e texto branco (color: white).
Tamanhos de Fontes (font-size)
O tamanho das letras foi ajustado para garantir uma boa leitura ao longo da página:
•	Texto Geral (body e input): Foi definido um tamanho padrão de 18px, que deixa a leitura bem confortável tanto para os textos comuns quanto para o que o usuário digita nos campos.
•	Título Principal (header h1): Ficou destacado com 26px, sendo a maior fonte do topo da página.
Bordas e Arredondamentos (border, border-radius, outline)
Para deixar o visual menos rígido e mais moderno, foram aplicados vários arredondamentos e demarcações de limites:
•	Arredondamento de Cantos (border-radius):
o	15px na caixa de .destaque.
o	12px nos .cartao e no form (formulário).
o	10px nas imagens (img).
o	8px no .botao-link, nos grupos de opções (fieldset) e no button.
o	7px nas caixas de digitação (input).
•	Linhas de Borda (border):
o	Os campos de texto (input) e os grupos do formulário (fieldset) ganharam uma borda fina de 1px solid (linha contínua) para delimitar o espaço de preenchimento.
o	O botão principal (button) teve sua borda padrão removida (border: none).
•	Borda de Foco (outline): Na parte de acessibilidade, quando um link, input ou botão é selecionado pelo teclado (:focus), surge uma borda externa amarela de 3px (outline: 3px solid #F2B544) afastada da caixa por 4px (outline-offset), ajudando na navegação visual.



