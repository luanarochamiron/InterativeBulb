# Interative Bulb Switch - Acender a Lâmpada

Um mini-projeto interativo, moderno e responsivo focado em manipulação de eventos e manipulação dinâmica do DOM (Document Object Model) desenvolvido com HTML5, CSS3 e JavaScript. O projeto simula o funcionamento de um interruptor digital, permitindo ao utilizador acender e apagar uma lâmpada em tempo real através de um botão de ação direta.

## Tecnologias Utilizadas

* HTML5: Estruturação semântica do contêiner principal, inserção da mídia da lâmpada e do botão de controle.
* CSS3: Estilização completa, uso de um tema escuro imersivo (*dark mode*), tipografia limpa e gerenciamento de filtros visuais.
* JavaScript: Manipulação do DOM para escuta de eventos de clique (`addEventListener`), alternância de classes de estado e substituição dinâmica de caminhos de imagem ou estilos de brilho.

## Funcionalidades e Técnicas Aplicadas

* Efeito Dinâmico de Iluminação (Glow Effect): Quando o botão "LIGAR" é acionado, a interface altera o estado visual da lâmpada incandescente apagada (escala de cinza/opaca) para uma versão vibrante e iluminada, podendo utilizar transições de filtros CSS como `filter: drop-shadow()` para simular a irradiação da luz.
* Interruptor de Ação Direta (Toggle Switch): Botão inferior minimalista estruturado em estilo vazado (*ghost button*) com bordas brancas finas e texto em caixa alta ("LIGAR" / "DESLIGAR"), que altera seu rótulo e comportamento dinamicamente conforme o estado atual do componente.
* Design Imersivo e de Alto Contraste: Uso estratégico de um plano de fundo preto puro (`#111` ou `#000`) focado em direcionar a atenção total do usuário para o objeto centralizado.
* Centralização Absoluta com Flexbox: Organização vertical perfeitamente simétrica da lâmpada e do botão de controle no centro exato da viewport.

## Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone 
