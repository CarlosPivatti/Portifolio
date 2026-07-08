# SP Cenografia | Cenografia Premium 🎪✨

Landing page institucional da **SP Cenografia**, desenvolvida com foco em alta conversão, design premium e experiência fluida para o usuário. O site apresenta o portfólio de stands corporativos e soluções cenográficas de alto impacto para feiras e eventos (como a APAS SHOW).

---

## 🚀 Funcionalidades

- **Design Responsivo & Fluido**: Utiliza unidades modernas como `clamp()` e CSS Grid para perfeita adaptação em dispositivos móveis, tablets e desktops.
- **Efeitos Premium**: Cabeçalho fixo com efeito de desfoque (`backdrop-filter: blur`), transições suaves de zoom nas imagens do portfólio ao passar o mouse (`hover`) e overlays dinâmicos.
- **Foco em Conversão (CTA)**: Botões de chamada para ação estrategicamente posicionados direcionando o cliente para o fechamento de projetos.
- **Integração Direta**: Botão flutuante fixo e seção de contato integrados diretamente ao WhatsApp para atendimento rápido.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estruturação semântica das seções (Header, Section, Nav, Footer).
- **CSS3 (Custom Properties & Grid)**: 
  - Variáveis globais (`:root`) para consistência de cores.
  - Layouts baseados em **CSS Grid** (`grid-template-columns: repeat(auto-fit, ...)`).
  - Animações e efeitos de transição nativos.
- **Typography**: Integração com Google Fonts utilizando as famílias *Playfair Display* (títulos sofisticados) e *Montserrat* (leitura limpa e moderna).

---

## 📂 Estrutura de Arquivos Recomendada

Para o correto funcionamento do projeto com base no código, organize o diretório da seguinte forma:

```bash
.
├── index.html              # Código principal fornecido
└── assets/                 # Pasta de recursos estáticos
    ├── logo.png            # Logotipo da empresa
    ├── banner-hero.jpg     # Imagem de fundo principal (Hero)
    └── projetos/           # Fotos do portfólio (APAS SHOW, etc.)
        ├── jazam (4).jpg
        ├── jazam (6).jpg
        ├── jazam (8).jpg
        ├── jazam (12).jpg
        ├── kidszone (2).JPG
        ├── kidszone (3).JPG
        └── kidszone (5).JPG
🎨 Paleta de Cores & Identidade
O projeto utiliza uma identidade visual corporativa luxuosa e atraente:

Laranja Premium (--gold): #e67e22 / #ff9f43 (Atração e destaque nos CTAs)

Fundo Escuro (--dark): #0c0c0c / #111111 (Sofisticação nas seções de rodapé e contato)

Contrastes: Gradientes suaves de #ffffff a #f5f5f5 para um visual limpo e moderno.

⚙️ Como Executar o Projeto
Clone ou baixe este repositório.

Certifique-se de incluir as imagens correspondentes dentro da pasta assets/.

Abra o arquivo index.html diretamente em qualquer navegador web ou utilize a extensão Live Server no VS Code para visualizar em tempo real.

📝 Notas de Implementação (Ajustes Técnicos Fixados)
O código HTML original possuía uma pequena correção aplicada na abertura da tag da classe .portfolio-grid (removido um < duplicado de <<div class="portfolio-grid">).

Dica técnica: O espaçamento superior do body (padding: top 90px;) deve ser corrigido no arquivo CSS para padding-top: 90px; para surtir efeito correto no alinhamento do cabeçalho fixo.

Desenvolvido para representar a excelência de +30 anos de tradição no mercado de grandes eventos.
