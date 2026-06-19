# vitor.ti — Sistemas, Sites e Lojas Virtuais

Este é um site de portfólio profissional e captação de clientes desenvolvido para apresentar os serviços de desenvolvimento da **vitor.ti**. O site conta com um design moderno em estilo de terminal/tecnologia, fundo interativo e um mini-jogo para engajar os visitantes.

## 🚀 Funcionalidades

* **Apresentação de Serviços:** Cards interativos detalhando especialidades como Integração com Mercado Pago, Sites Profissionais, Lojas Virtuais e Sistemas Customizados.
* **Fundo Dinâmico:** Um efeito visual de rede de partículas em elemento `<canvas>` que se move e reage à posição do ponteiro do mouse.
* **Mini-Jogo Integrado:** Um minigame chamado "Caça-Bugs" onde o usuário pode clicar em emojis de bugs voadores para somar pontos enquanto navega.
* **Botões de Orçamento Rápidos:** Links inteligentes que redirecionam o usuário diretamente para o WhatsApp com mensagens personalizadas baseadas no serviço clicado.

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estruturação semântica de todo o conteúdo.
* **CSS3:** Estilização baseada em variáveis CSS, animações em `@keyframes`, layout responsivo com Grid/Flexbox e fontes em estilo monoespaçado.
* **JavaScript (Vanilla):** Lógica do mini-jogo de capturar bugs, renderização física e lógica das partículas do canvas, e manipulação dinâmica dos links de contato.

## 💻 Como Rodar o Projeto

Como o site é construído puramente com tecnologias front-end nativas, não há necessidade de instalar dependências.

1. Baixe ou clone este repositório em sua máquina.
2. Dobre o clique no arquivo `index.html` (ou o nome que deu ao seu arquivo) para abri-lo diretamente no navegador.

## ⚙️ Configuração do WhatsApp

Para que os botões de contato enviem as mensagens diretamente para a sua conta, siga estes passos:

1. Abra o arquivo do código fonte do site.
2. Localize a tag `<script>` no final do documento.
3. Altere o valor da variável `NUMERO_WHATSAPP` para o seu número real (com o código do país + DDD). Exemplo:
   ```javascript
   const NUMERO_WHATSAPP = "5511999998888";
   ```
4. Salve o arquivo e atualize o navegador.

## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se livre para usar e modificar para o seu negócio.

---
Desenvolvido com 💙 por [vitor.ti](https://vitor_ti_web)
