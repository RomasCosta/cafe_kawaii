# ☕ Kawaii Café

Uma cafeteria japonesa moderna e acolhedora, onde cada xícara conta uma história de doçura e tradição.

## 🌸 Sobre o Projeto

O Kawaii Café é um site responsivo desenvolvido para uma cafeteria japonesa, combinando elementos tradicionais da cultura japonesa com um design moderno e interativo. O projeto oferece uma experiência visual única com animações suaves, efeitos de parallax e uma interface intuitiva.

## ✨ Características

- **Design Responsivo**: Adaptável a todos os dispositivos (desktop, tablet, mobile)
- **Animações Interativas**: Efeitos de hover, scroll suave e animações de entrada
- **Tema Japonês**: Paleta de cores inspirada na cultura japonesa
- **Navegação Fluida**: Scroll suave entre seções
- **Formulário de Contato**: Validação e feedback visual
- **Efeitos Visuais**: Partículas flutuantes e efeitos de parallax
- **Tipografia Elegante**: Fonte Noto Sans JP para autenticidade japonesa

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica e acessível
- **CSS3**: Estilos modernos com Flexbox e Grid
- **JavaScript (Vanilla)**: Interatividade e animações
- **Google Fonts**: Tipografia Noto Sans JP

## 📁 Estrutura do Projeto

```
cafe_kawaii/
├── index.html          # Página principal
├── style.css           # Estilos CSS
├── script.js           # Funcionalidades JavaScript
└── README.md           # Documentação do projeto
```

## 🚀 Como Executar

1. **Clone ou baixe o projeto**
2. **Abra o arquivo `index.html`** em qualquer navegador moderno
3. **Ou use um servidor local**:
   ```bash
   # Com Python
   python -m http.server 8000
   
   # Com Node.js (http-server)
   npx http-server
   
   # Com Live Server (VS Code)
   # Instale a extensão Live Server e clique com botão direito no index.html
   ```

## 🎨 Seções do Site

### 🏠 Início (Hero)
- Apresentação principal com título animado
- Decorações flutuantes (🌸 🍵 🍰)
- Efeito de parallax no fundo

### 📋 Menu
- Grid responsivo com itens do cardápio
- Animações de entrada ao fazer scroll
- Efeitos de hover interativos
- Preços destacados

### ℹ️ Sobre
- História da cafeteria
- Características principais
- Imagem placeholder estilizada

### 📞 Contato
- Informações de localização e horários
- Formulário de contato funcional
- Validação e feedback visual

## 🎯 Funcionalidades JavaScript

- **Scroll Suave**: Navegação fluida entre seções
- **Parallax**: Efeito de movimento no hero
- **Intersection Observer**: Animações ao entrar na viewport
- **Efeito de Digitação**: Animação no título principal
- **Partículas Flutuantes**: Elementos decorativos animados
- **Validação de Formulário**: Feedback visual no envio
- **Header Dinâmico**: Esconde/mostra conforme scroll
- **Links Ativos**: Destaque da seção atual na navegação

## 📱 Responsividade

O site é totalmente responsivo com breakpoints para:
- **Desktop**: > 768px
- **Tablet**: 768px - 480px  
- **Mobile**: < 480px

## 🎨 Paleta de Cores

- **Primária**: #d4a574 (Dourado japonês)
- **Secundária**: #c9a96e (Dourado escuro)
- **Texto**: #5a4a3a (Marrom escuro)
- **Texto Secundário**: #8b7355 (Marrom médio)
- **Fundo**: #fdf6e3 (Creme claro)
- **Cards**: #faf8f3 (Branco cremoso)

## 🔧 Personalização

### Alterando Cores
Edite as variáveis CSS no arquivo `style.css`:
```css
:root {
    --primary-color: #d4a574;
    --secondary-color: #c9a96e;
    --text-color: #5a4a3a;
    --bg-color: #fdf6e3;
}
```

### Adicionando Itens ao Menu
No arquivo `index.html`, adicione novos itens na seção `.menu-grid`:
```html
<div class="menu-item">
    <div class="menu-icon">🍮</div>
    <h3>Nome do Item</h3>
    <p>Descrição do item</p>
    <span class="price">R$ XX,XX</span>
</div>
```

### Modificando Informações de Contato
Atualize os dados na seção `.contact-info` do `index.html`.

## 🌟 Recursos Especiais

- **Efeito de Loading**: Transição suave ao carregar a página
- **Animações CSS**: Keyframes personalizados para movimento
- **Gradientes**: Backgrounds com gradientes suaves
- **Sombras**: Box-shadows para profundidade
- **Emojis**: Uso criativo de emojis como ícones
- **Backdrop Filter**: Efeito de blur no header

## 📄 Licença

Este projeto é de código aberto e está disponível sob a licença MIT.

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para:
- Reportar bugs
- Sugerir melhorias
- Adicionar novas funcionalidades
- Melhorar a documentação

## 📞 Contato

Para dúvidas ou sugestões sobre este projeto, entre em contato através do formulário no site ou abra uma issue no repositório.

---

**Desenvolvido com ❤️ e ☕ para uma experiência kawaii!**
