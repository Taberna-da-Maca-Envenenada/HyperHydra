<p align="center">
  <img src="assets/branding/logo_primary_option4.png" alt="Hyper Hydra Logo" width="180" />
</p>

<h1 align="center">Hyper Hydra</h1>

<p align="center">
  <strong>Gerenciador e launcher descentralizado de projetos criativos e de software — com visual de menu de console.</strong><br/>
  Organize, abra e sincronize projetos locais e colaborativos via Google Drive ou GitHub sem servidores intermediários.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/versão-v0.9.24%20Beta-6C4DFF?style=flat-square" alt="Versão" />
  <img src="https://img.shields.io/badge/plataforma-Windows%2010%2F11-29B6F6?style=flat-square" alt="Windows" />
  <img src="https://img.shields.io/badge/arquitetura-Descentralizada-00C853?style=flat-square" alt="Descentralizada" />
</p>

---

## Principais Recursos

- **Interface Dark estilo Console:** carrossel central com capas em destaque (incluindo suporte a `.jxl` e opção de manter proporção centralizada sem cortar), brilho ambiente dinâmico pela cor do projeto, navegação por teclado (`←`/`→`) e scroll do mouse.
- **Atalhos Rápidos no Hover:** abra a pasta do projeto, execute programas (`.exe`), abra arquivos específicos (no app padrão ou via *"Abrir com..."* do Windows) e acesse sites em 1 clique.
- **Sincronização Direta com Google Drive (via Link):**
  - Login oficial Google OAuth 2.0 em 1 clique (sem precisar instalar Google Drive para Desktop).
  - **Explorador Visual de Pastas e Exclusões:** selecione em **azul** o que enviar, em **vermelho** o que ignorar (com **`Shift + Clique`** para selecionar vários em sequência), e adicione extensões diretamente sem `*` separadas por `,`, `;` ou `/` (ex.: `.psd, .ai; .blend / .tmp`) ou pelo botão direito na pasta.
  - **Envio Incremental (Delta) + Árvore Ordenada:** envia apenas arquivos novos ou modificados (comparando data de modificação + tamanho) com árvore hierárquica ordenada (`.hyperhydra/drive_file_tree.json`) e **Barra de Progresso e Fila de Envios** em tempo real no canto inferior direito.
- **Colaboração Completa:**
  - Separação visual entre **atualizações disponíveis (azul)** e **pendências abertas (vermelho)** visíveis para todos os colaboradores, com envio para **Todos**, **Cargos específicos** ou pessoa individual e comentário obrigatório ao resolver.
  - **Lista de Tarefas** estilo Microsoft To Do (atribuição por pessoa ou cargo, urgência com raio, arrastar para reordenar e integração com MS To Do / Google Tasks / Todoist / Trello / Notion).
  - **Chat Transparente** no projeto (atalho `Espaço`, cores por cargo ou por pessoa e persistência local/Drive).
- **Organização & Privacidade:**
  - Múltiplas **categorias/perfis**, projetos **favoritos** (por categoria ou globais), **Finalizados**, **Arquivados** e **Projetos/Categorias Secretas protegidas por PIN**.
  - Compartilhamento de categorias inteiras no modo **Zero-Leak** com **seleção visual de projetos** (brilho azul/vermelho + `Shift + Clique`), convites sutis para novos projetos, botão direito → **"Buscar outros projetos"** e **reconhecimento automático de colaboradores** pelas permissões do Drive.
- **Segurança & Atualizações Automáticas:**
  - Tokens OAuth criptografados localmente com **Windows DPAPI** (`CryptProtectData`), sessão local isolada com cookie `HttpOnly; SameSite=Strict` e proteção anti-CSRF.
  - **Auto-Update via GitHub Releases** com validação **SHA-256** ao iniciar o app e a cada 12 horas com a janela ativa.

---

## Instalação Rápida (Windows 10/11)

Não é necessário instalar Python nem Flutter para usar a versão portátil:

1. Baixe o pacote portátil **`HyperHydra-v0.9.24-Windows-Portable.zip`**.
2. Extraia toda a pasta `HyperHydra` para um local no seu computador (ex.: `Documentos\HyperHydra`).
3. Dê dois cliques em **`Hyper Hydra.vbs`** *(ou execute `Criar Atalho na Area de Trabalho.vbs` para criar o ícone na Área de Trabalho)*.

---

## Como Empacotar uma Nova Versão (Desenvolvimento)

```powershell
# 1. Atualize "version" em launcher/version.json (ex.: "0.9.3")
# 2. Gere o pacote portátil + pacote leve de Auto-Update + SHA-256:
powershell -ExecutionPolicy Bypass -File scripts\build_release.ps1
```

Os arquivos são gerados em `dist/`:
- `HyperHydra-vX.Y.Z-Windows-Portable.zip` — pacote completo para novos usuários/testadores.
- `HyperHydra-Update.zip` + `HyperHydra-Update.zip.sha256` — anexos para o **GitHub Releases** público (`Taberna-da-Maca-Envenenada/HyperHydra`).

---

<p align="center">
  Desenvolvido por <strong>Taberna da Maçã Envenenada</strong> • Todos os direitos reservados.
</p>
