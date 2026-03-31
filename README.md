# FLAV — Pizzaria Suburbanos

Dashboard estratégico e financeiro para gestão de pizzaria. Construído com React puro e gráficos SVG nativos — **sem dependências externas**, funciona offline.

## 🚀 Ver ao vivo

> **GitHub Pages:** `https://<seu-usuario>.github.io/flav-suburbanos`
> *(disponível automaticamente após o deploy — veja instruções abaixo)*

## 📸 Funcionalidades

- **Dashboard** — faturamento, lucro bruto/líquido, margem, ticket médio e gráficos diários
- **Matriz Estratégica** — scatter plot Margem × Volume com quadrantes (Estrela / Oportunidade / Popular / Problema)
- **Copiloto IA** — chat conectado à API Anthropic para análise estratégica em linguagem natural
- **Cardápio** — edição inline de preços e custos variáveis com recálculo instantâneo
- **Custos** — gestão de custos fixos mensais com preview de impacto
- **Avisos** — alertas automáticos de margem negativa, queda de volume e concentração de receita

## 🛠 Tecnologias

- React 18 (via CDN, UMD)
- Gráficos SVG nativos (sem Recharts ou outra biblioteca de charts)
- Armazenamento local via `localStorage`
- API Anthropic `claude-sonnet-4-5` no Copiloto

## 📂 Estrutura

```
flav-suburbanos/
├── index.html   # Aplicação completa (single-file)
└── README.md
```

## ▶️ Como usar localmente

Basta abrir o `index.html` no navegador — não precisa de servidor.

```bash
# Opção 1: abrir direto
open index.html

# Opção 2: servidor local simples
npx serve .
# ou
python3 -m http.server 8080
```

## 🌐 Deploy no GitHub Pages

### Passo a passo (primeira vez)

1. Crie um repositório novo no GitHub chamado `flav-suburbanos`
2. Faça o upload dos arquivos (ou via terminal):

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/<seu-usuario>/flav-suburbanos.git
git push -u origin main
```

3. No GitHub, vá em **Settings → Pages**
4. Em *Source*, selecione **Deploy from a branch**
5. Escolha a branch `main` e pasta `/ (root)`
6. Clique em **Save**

Após alguns segundos o site estará em:
`https://<seu-usuario>.github.io/flav-suburbanos`

### Atualizar depois

```bash
git add .
git commit -m "atualização"
git push
```

## 🔑 Copiloto IA (opcional)

O Copiloto usa a API da Anthropic. Para funcionar, a requisição precisa ser feita de um contexto que permita a chamada para `api.anthropic.com` (ex: GitHub Pages funciona; `file://` local pode bloquear por CORS).

Se preferir desativar o Copiloto, remova a aba `copilot` do array `TABS` no `index.html`.

## 📄 Licença

MIT
