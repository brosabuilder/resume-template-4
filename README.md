# Bruce Banner Photography — Portfolio

Um site de portfolio editorial premium para fotógrafo profissional, inspirado no estilo visual do alitwotimes.com/bio.

## ✨ Características

- **Tipografia gigante** com fonte Bebas Neue
- **Fundo escuro** com efeito de grain/noise sutil
- **Scroll narrativo** com animações suaves (Framer Motion)
- **Navegação com pills** e scroll spy automático
- **Layout editorial** com muito espaço negativo
- **Imagens em P&B** com hover para colorido
- **Totalmente responsivo**

## 🛠 Stack

- React 18 + TypeScript
- Vite
- Tailwind CSS
- Framer Motion
- shadcn/ui utilities

## 🚀 Como rodar

```bash
# Instalar dependências
npm install

# Rodar em desenvolvimento
npm run dev

# Build para produção
npm run build
```

## 📁 Estrutura

```
src/
├── components/
│   ├── Navigation.tsx    # Menu fixo com pills
│   ├── Hero.tsx          # Seção inicial
│   ├── About.tsx         # Sobre + imagens
│   ├── Skills.tsx        # Lista de habilidades
│   ├── Work.tsx          # Portfolio de projetos
│   ├── Education.tsx     # Formação acadêmica
│   ├── Writing.tsx       # Artigos publicados
│   ├── Speaking.tsx      # Palestras
│   ├── Contact.tsx       # Contato
│   └── GrainOverlay.tsx  # Efeito de noise
├── hooks/
│   └── useActiveSection.ts
├── pages/
│   └── Index.tsx
└── lib/
    └── utils.ts
```

## 🎨 Design

O design segue princípios de portfolio editorial de alto impacto:

- Tipografia como elemento principal
- Hierarquia visual clara
- Ritmo de leitura controlado
- Imagens grandes e impactantes
- Muito espaço em branco

## 📝 Licença

MIT

