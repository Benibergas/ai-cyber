# 🛡️ AntiRastreamento – Extensão Web

## 📖 Introdução

O **AntiRastreamento** é uma extensão de navegador desenvolvida no contexto da *Avaliação Intermediária*.  
O projeto tem como propósito **identificar e mitigar técnicas de rastreamento online**, fornecendo ao usuário uma visão clara de sua exposição digital.

Ao interceptar cookies, conexões suspeitas, tentativas de fingerprinting e hijacking, a extensão atua como uma camada extra de proteção. Além disso, apresenta um **painel interativo** que facilita a análise em tempo real dos riscos.

---

## 🔍 O que a Extensão Faz

- 🌐 **Conexões de Terceiros** → bloqueia domínios conhecidos de rastreadores.  
- 🍪 **Cookies** → identifica cookies injetados e remove automaticamente os de terceiros.  
- ⚖️ **Sincronismo de cookies** → monitora quando o mesmo cookie aparece em múltiplos domínios.  
- 🗄️ **Storage Local** → contabiliza chaves gravadas em `localStorage` e `sessionStorage`.  
- 🎭 **Proteções Anti-Fingerprinting**:  
  - Canvas, WebGL, Áudio, Fontes, Hardware, Memória, Bateria, Plugins e Timing attacks.  
- ⚠️ **Proteções Anti-Hijacking**:  
  - Intercepta `setAttribute` e `addEventListener` maliciosos.  
  - Bloqueia redirecionamentos externos.  
  - Monitora iframes e scripts inline suspeitos.  
- 📊 **Painel de Controle**: exibe score de privacidade, estatísticas da sessão, lista de domínios e logs de atividades.  
- 📝 **Relatório Exportável**: salva todas as informações em arquivo JSON para consulta posterior.  
- ✅ **Whitelist**: permite criar exceções para domínios confiáveis.  

---

## 📊 Metodologia de Pontuação

A extensão calcula um **Score de Privacidade** que aumenta conforme ameaças são detectadas:

| Evento Observado           | Pontuação |
|-----------------------------|-----------|
| Cookie de Terceiro          | +1        |
| Rastreadores Bloqueados     | +2        |
| Sincronismo de Cookie       | +2        |
| Fingerprinting Detectado    | +3        |
| Hijacking Detectado         | +5        |

### Escalas de Risco

- 🟢 **0 a 10** → Navegação Segura  
- 🔵 **11 a 30** → Baixo Risco  
- 🟠 **31 a 60** → Risco Moderado  
- 🔴 **Acima de 60** → Alto Risco  

---

## ⚙️ Instalação

### Firefox
1. Acesse `about:debugging`.  
2. Clique em **Este Firefox**.  
3. Selecione **Carregar extensão temporária**.  
4. Aponte para o `manifest.json`.  

### Chrome / Edge
1. Vá até `chrome://extensions/`.  
2. Ative o **Modo Desenvolvedor**.  
3. Clique em **Carregar sem compactação**.  
4. Escolha a pasta raiz do projeto.  

---

## 📂 Estrutura

```
plugin-ciber/
├── manifest.json       # Manifesto da extensão
├── background.js       # Processamento em segundo plano
├── content.js          # Scripts injetados nas páginas
├── popup.html          # Interface do usuário
├── popup.css           # Estilo visual
├── popup.js            # Lógica de interação
├── icon.png            # Ícone do plugin
├── teste-hijack.html   # Página para simulação de hijacking
└── README.md           # Documentação
```

---

## 🖥️ Como Usar

1. Clique no ícone da extensão para abrir o **popup**.  
2. Verifique o **score de privacidade** e as estatísticas em tempo real.  
3. Utilize os **toggles** para ligar/desligar cada proteção.  
4. Adicione domínios confiáveis na **whitelist**.  
5. Gere relatórios com a opção **Exportar Relatório**.  
6. Limpe os dados sempre que necessário (**Reset Score** ou **Limpar Dados**).  

---

## 🧪 Testando

O arquivo `teste-hijack.html` permite simular cenários de hijacking.  
Abra-o no navegador com a extensão habilitada e verifique:  
- Mensagens de alerta no console.  
- Logs exibidos no painel do popup.  

---

## 📚 Contexto Acadêmico

Este trabalho atende aos critérios definidos pela atividade:  
- Detecção de conexões de terceiros.  
- Identificação de cookies (primeira/terceira parte).  
- Armazenamento local (HTML5).  
- Proteções contra hijacking e fingerprinting.  
- Relatório de ameaças com score de risco.  
- Interface clara e configurável pelo usuário.  

---

## 👤 Autor

**Beni Sliozbergas** – Projeto desenvolvido para a disciplina de **Cibersegurança (Insper)**.  

---

⚠️ **Aviso Importante**: Esta é uma ferramenta **educacional**. Não deve ser utilizada em ambientes de produção sem revisão e testes de segurança adicionais.
