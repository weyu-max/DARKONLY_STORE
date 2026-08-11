# 🔳 DarkOnly Store (DOS) 🔳

A DarkOnly Store é uma plataforma de gerenciamento e distribuição de jogos independente, projetada com uma estética retro (Windows 98 / Pou Style) e focada em performance e liberdade.

## 🚀 Funcionalidades Principais

- **Visual Clássico:** Interface inspirada nos sistemas operacionais do fim dos anos 90, com janelas beveled e paleta de cores personalizada.
- **Motor de Download Próprio:** Sistema de download manual que ignora falhas de SSL em dispositivos antigos, garantindo compatibilidade total.
- **Gerenciador de Jogos:** Identifica apps instalados, permite abrir, instalar APKs baixados ou desinstalar jogos diretamente da loja.
- **Analisador de Versão:** Compara automaticamente a build instalada com a última release do seu GitHub.
- **Modo Offline:** Exibe seus jogos instalados com ícones reais do sistema mesmo sem conexão com a internet.
- **Conteúdo Rico:** Extrai descrições detalhadas diretamente do `README.md` dos seus repositórios.

## 🛠️ Guia do Desenvolvedor (Como integrar seus jogos)

Para que o DOS identifique e exiba seus jogos perfeitamente, siga este padrão em seus repositórios no GitHub:

1. **Repositório Público:** O repositório deve estar como público para a API do DOS conseguir ler.
2. **Releases:**
   - Crie uma Release (ex: `v1.0`).
   - Anexe o arquivo `.apk` nos Assets.
   - Adicione um arquivo `icon.png` (512x512 sugerido) nos Assets da release para o ícone do jogo.
   - Anexe capturas de tela com nome começando por `screenshot` (ex: `screenshot1.png`).
3. **Documentação:** O conteúdo do seu `README.md` será usado como a seção "Sobre este jogo" na loja. Use markdown à vontade!
4. **Metadados (Opcional):** Adicione no corpo da Release:
   - `minSdk: 21` (Para indicar a versão mínima do Android).

## 💻 Créditos

- **Ideia Original e Design:** [weyu-max](https://github.com/weyu-max)
- **Desenvolvimento e Código:** DarkOnly Agent (via Gemini API)

---
*Este projeto é uma biblioteca pessoal e não distribui softwares maliciosos. Respeite sempre os direitos autorais.*
