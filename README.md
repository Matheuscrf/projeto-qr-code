# 🔲 Gerador de QR Code

<div align="center">
  <img src="img/qrcode.png" alt="QR Code" width="150">
  
  ### Aplicação web para geração instantânea de QR Codes a partir de URLs ou textos
  
  ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
  ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
</div>

---

## 📋 Sobre o Projeto

O **Gerador de QR Code** é uma aplicação web moderna e intuitiva que permite aos usuários criar QR Codes personalizados de forma rápida e simples. Basta inserir uma URL ou qualquer texto e a aplicação gera instantaneamente um QR Code escaneável.

Este projeto foi desenvolvido como parte da **Formação Front-End**, demonstrando conceitos fundamentais de desenvolvimento web, incluindo manipulação do DOM, consumo de APIs externas e design responsivo.

---

## ✨ Funcionalidades

- ✅ **Geração Instantânea**: Crie QR Codes em tempo real
- ✅ **Suporte a URLs e Textos**: Aceita qualquer tipo de conteúdo
- ✅ **Interface Intuitiva**: Design limpo e fácil de usar
- ✅ **Feedback Visual**: Animações e mensagens de status
- ✅ **Atalhos de Teclado**: Pressione Enter para gerar
- ✅ **Limpeza Automática**: Remove o QR Code ao limpar o campo
- ✅ **Responsivo**: Funciona em diferentes dispositivos

---

## 🚀 Tecnologias Utilizadas

- **HTML5**: Estruturação semântica da aplicação
- **CSS3**: Estilização moderna com transições e animações
- **JavaScript (Vanilla)**: Lógica de interação e consumo de API
- **Google Fonts**: Fonte Roboto para tipografia
- **QR Server API**: API externa para geração dos QR Codes

---

## 🎯 Como Funciona

1. **Digite**: Insira uma URL ou texto no campo de entrada
2. **Gere**: Clique no botão "Gerar QR Code" ou pressione Enter
3. **Visualize**: O QR Code é exibido instantaneamente
4. **Use**: Escaneie o código gerado com seu dispositivo móvel

### 🔧 Recursos Técnicos

- **Event Listeners**: Captura de eventos de clique e teclado
- **Manipulação do DOM**: Atualização dinâmica da interface
- **Consumo de API**: Integração com QR Server API
- **CSS Transitions**: Animações suaves na interface
- **Validação**: Verifica se há conteúdo antes de gerar

---

## 📁 Estrutura do Projeto

```
16_GERADOR_DE_QR_CODE/
│
├── index.html          # Página principal da aplicação
├── README.md           # Documentação do projeto
│
├── css/
│   └── style.css       # Estilos e animações
│
├── js/
│   └── script.js       # Lógica da aplicação
│
└── img/
    └── qrcode.png      # Imagem placeholder
```

---

## 💻 Como Executar

### Pré-requisitos

- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Conexão com a internet (para carregar fontes e API)

---

## 🎨 Características do Design

- **Paleta de Cores**:
  - Verde Principal: `#34db7a`
  - Verde Escuro: `#086824`
  - Branco: `#fff`
  - Cinzas: `#444`, `#777`, `#ccc`

- **Tipografia**: Roboto (Google Fonts)
- **Layout**: Centralizado e responsivo
- **Animações**: Transições suaves com CSS
- **UX**: Feedback visual imediato ao usuário

---

## 🌐 API Utilizada

Este projeto utiliza a **QR Server API** para gerar os códigos QR:

```
https://api.qrserver.com/v1/create-qr-code/
```

**Parâmetros**:
- `size`: Tamanho da imagem (150x150)
- `data`: Conteúdo a ser codificado

**Exemplo**:
```javascript
https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=https://exemplo.com
```

---

## 📝 Funcionalidades JavaScript

### Geração do QR Code
```javascript
function generateQrCode()
```
- Valida o input do usuário
- Atualiza o texto do botão
- Faz requisição à API
- Exibe o QR Code gerado

### Event Listeners
- **Click no botão**: Gera o QR Code
- **Enter no input**: Atalho para gerar
- **Keyup no input**: Limpa a área quando vazio

---

## 🎓 Aprendizados

Este projeto demonstra:
- ✅ Manipulação do DOM com JavaScript
- ✅ Event handling e eventos de teclado
- ✅ Consumo de APIs externas
- ✅ Design responsivo com CSS
- ✅ Validação de formulários
- ✅ Transições e animações CSS
- ✅ Estruturação de código limpo e organizado

---

## 🔮 Possíveis Melhorias Futuras

- [ ] Download da imagem do QR Code
- [ ] Escolha de cores personalizadas
- [ ] Diferentes tamanhos de QR Code
- [ ] Histórico de QR Codes gerados
- [ ] Modo escuro (dark mode)
- [ ] Compartilhamento social
- [ ] QR Code com logo personalizado
- [ ] Suporte offline (PWA)

---

## 👨‍💻 Desenvolvimento

Este projeto foi desenvolvido como parte da **Formação Front-End** no curso da Udemy, com foco em práticas modernas de desenvolvimento web e experiência do usuário.

---

## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se livre para usar, modificar e distribuir.

---

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para:
- 🐛 Reportar bugs
- 💡 Sugerir novas funcionalidades
- 🔧 Enviar pull requests
- ⭐ Dar uma estrela no projeto

---

<div align="center">
  <p>Desenvolvido com 💚 e JavaScript</p>
  <p>⭐ Se este projeto foi útil, considere dar uma estrela!</p>
</div>
