☕ Bucker’s Café — Site Institucional
Um site moderno, responsivo e elegante para cafeterias, desenvolvido com Bootstrap 5.
Baseado no template gratuito Barista Cafe da Tooplate, totalmente traduzido e customizado para o Bucker’s Café. 

🎯 Visão Geral
Este projeto é um site institucional completo para cafeterias, com:

Página inicial com slider de imagens em efeito “zoom”
Seção “Sobre Nós” com vídeo de fundo
Apresentação da equipe de baristas
Cardápio interativo (Café da Manhã & Bebidas)
Depoimentos de clientes com design em linha do tempo
Formulário de reserva de mesa (página separada)
Mapa integrado do Google Maps (centro de São Paulo)
Rodapé com horários, contato e redes sociais
Favicon personalizado e ícones responsivos
🖥️ Tecnologias Utilizadas
HTML5 & CSS3
Bootstrap 5 (Framework responsivo)
jQuery & Vegas.js (Slider de fundo)
Google Fonts (Plus Jakarta Sans)
Bootstrap Icons
Google Maps Embed API
📁 Estrutura do Projeto


buckers-cafe/
├── index.html                 # Página principal
├── reservation.html           # Página de reserva de mesa
├── css/
│   ├── bootstrap.min.css
│   ├── bootstrap-icons.css
│   ├── tooplate-barista.css   # Estilos personalizados
│   └── vegas.min.css
├── js/
│   ├── bootstrap.min.js
│   ├── jquery.min.js
│   ├── click-scroll.js
│   ├── custom.js
│   ├── jquery.sticky.js
│   └── vegas.min.js
├── images/
│   ├── coffee-beans.png       # Logo da navbar
│   ├── favicon.ico            # Ícone do site (na raiz)
│   ├── team/                  # Fotos da equipe
│   ├── reviews/               # Fotos dos clientes
│   └── barman-with-fruits.jpg # Imagem da página de reserva
├── videos/
│   └── pexels-mike-jones-9046237.mp4 # Vídeo de fundo (Sobre Nós)
└── README.md                  # Este arquivo


🚀 Como Usar / Instalar
Opção 1: Executar Localmente (Recomendado)
Baixe ou clone este repositório:

git clone https://github.com/Saulgsj-dev/bucker-s-caf-.git
cd buckers-cafe


Abra o projeto:
Dê um duplo clique em index.html para abrir no navegador padrão.
Ou use o Live Server (extensão do VS Code) para um servidor local com recarregamento automático.
Opção 2: Hospedar Online
Faça upload de toda a pasta para seu servidor web (via FTP, cPanel, Netlify, Vercel, GitHub Pages, etc.).
Certifique-se de manter a estrutura de pastas (css/, js/, images/, videos/).
✏️ Como Personalizar
✅ Alterar Textos
Todos os textos já estão em português do Brasil. Para editar:

Abra index.html ou reservation.html em qualquer editor de texto (VS Code, Sublime, Notepad++).
Busque por palavras-chave como “Bucker’s Café”, “Reserve uma mesa”, etc.
✅ Alterar Cores
Edite o arquivo css/tooplate-barista.css — as cores principais estão definidas nas variáveis CSS no início do arquivo ou em classes como .custom-btn, .section-bg, etc.

✅ Alterar Imagens
Substitua os arquivos dentro da pasta images/ mantendo os mesmos nomes (ex: coffee-beans.png, barman-with-fruits.jpg) para não quebrar os links.

✅ Alterar Localização do Mapa
No arquivo index.html, na seção de contato (#section_5), edite o src do <iframe> do Google Maps. Use o Google Maps para gerar um novo link com sua localização exata.

📄 Licença
Este projeto é baseado no template Barista Cafe, disponibilizado gratuitamente pela Tooplate .

✅ Você pode usar este template para fins comerciais ou pessoais.
❌ Não é permitido revender ou redistribuir o template como seu.
ℹ️ Créditos ao autor original devem ser mantidos no rodapé (já incluídos). 

🔗 Termos de Uso da Tooplate

🙏 Créditos
Template Original: Barista Cafe — Tooplate #2137
Desenvolvedor / Tradutor / Customizador: Seu Nome ou Empresa (Bucker’s Café)
Ícones: Bootstrap Icons
Fonte: Plus Jakarta Sans — Google Fonts
Biblioteca Slider: Vegas.js
🆘 Suporte
Encontrou um bug? Quer sugerir uma melhoria? Abra uma Issue neste repositório ou entre em contato:

📧 E-mail: oi@buckerscafe.com
☕ Local: São Paulo, SP — Brasil

📸 Prévia do Site
(Insira aqui prints ou um link para demonstração ao vivo, se aplicável)

✅ Pronto para uso!
Personalize, hospede e encante seus clientes com o Bucker’s Café.

“Bom café é feito com paixão — e este site também.” ☕ 

📌 Dica Final:
Salve este arquivo como README.md na raiz do seu projeto. Ele será exibido automaticamente no GitHub e ajudará qualquer pessoa (inclusive você no futuro!) a entender e manter o projeto.

Se quiser, posso gerar também uma versão em PDF, adicionar badges de tecnologia, ou criar um CHANGELOG.md — é só pedir! 😊