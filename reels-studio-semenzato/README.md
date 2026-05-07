# 🎬 Reels Studio Pro - Semenzato Edition

Ferramenta profissional para criação de capas de Reels do Instagram com IA integrada (Google Gemini).

## 🚀 Como Colocar no Ar na Vercel

### Opção 1: Deploy via GitHub (Recomendado)

1. **Criar repositório no GitHub:**
   - Acesse [github.com](https://github.com) e faça login
   - Clique em "New repository"
   - Nome: `reels-studio-semenzato`
   - Deixe como público ou privado
   - Clique em "Create repository"

2. **Fazer upload dos arquivos:**
   - Na página do repositório, clique em "uploading an existing file"
   - Arraste os arquivos `index.html` e `vercel.json`
   - Clique em "Commit changes"

3. **Conectar à Vercel:**
   - Acesse [vercel.com](https://vercel.com) e faça login
   - Clique em "Add New Project"
   - Importe o repositório que você criou
   - Clique em "Deploy"
   - Pronto! Seu site estará no ar em segundos

### Opção 2: Deploy Direto via CLI

1. **Instalar Vercel CLI:**
   ```bash
   npm i -g vercel
   ```

2. **Fazer login:**
   ```bash
   vercel login
   ```

3. **Fazer deploy:**
   ```bash
   cd reels-studio-semenzato
   vercel --prod
   ```

### Opção 3: Deploy via Interface Web

1. Acesse [vercel.com/new](https://vercel.com/new)
2. Arraste a pasta do projeto para a área de upload
3. Clique em "Deploy"

## 🔑 Configurar a API do Google Gemini

1. Acesse [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Clique em "Get API Key" ou "Create API Key"
3. Copie a chave gerada
4. No site, clique em "⚙️ Configurar API"
5. Cole sua chave e clique em "Salvar"

A chave ficará salva no navegador (localStorage) e não será compartilhada.

## ✨ Funcionalidades

- ✅ Pré-visualização em tempo real
- ✅ 3 layouts profissionais (Modern, Centered, Sidebar)
- ✅ Gerador de títulos virais com IA
- ✅ Gerador de legendas estratégicas com IA
- ✅ Personalização de cores e opacidade
- ✅ Upload de imagens personalizadas
- ✅ Interface responsiva e moderna

## 📦 Estrutura do Projeto

```
reels-studio-semenzato/
├── index.html        # Aplicação completa (HTML + React + CSS)
├── vercel.json       # Configuração do Vercel
└── README.md         # Este arquivo
```

## 🛠️ Tecnologias Utilizadas

- React 18
- Tailwind CSS
- Lucide Icons
- Google Gemini AI (gemini-2.0-flash-exp)

## 📝 Melhorias Implementadas

Comparado ao código original, foram feitas as seguintes melhorias:

1. **Armazenamento Seguro da API Key**: A chave agora é salva no localStorage do navegador
2. **Interface para Configuração**: Modal dedicado para configurar a API
3. **Feedback Visual**: Indicador se a API está configurada ou não
4. **Modelo Atualizado**: Usando `gemini-2.0-flash-exp` (mais recente)
5. **Melhor Tratamento de Erros**: Mensagens de erro mais claras
6. **Cópia Melhorada**: Usa a API moderna Clipboard quando disponível

## 📄 Licença

Projeto desenvolvido para uso pessoal e profissional.

---

Desenvolvido com ❤️ para José Carlos Semenzato
