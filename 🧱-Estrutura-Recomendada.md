# 🧱 Estrutura Recomendada para Scripts Modulares Tampermonkey

Esta página define como estruturar scripts Tampermonkey seguindo os princípios do repositório `tampermonkey-modular-template`.

---

## 🎯 Objetivo

Garantir que todo script nasça:
- Pronto para se comunicar com outros scripts (entre abas ou domínios)
- Organizado, escalável e fácil de integrar
- Separado em responsabilidades visuais e funcionais

---

## 🔧 Estrutura Base do Script

```js
// ==UserScript==
// @name         Meu Script Modular
// @namespace    http://tampermonkey.net/
// @version      1.0
// @description  Script com estrutura modular e comunicação embutida
// @match        https://exemplo.com/*
// @grant        GM_setValue
// @grant        GM_getValue
// @grant        GM_addValueChangeListener
// 📄 Manifesto: https://github.com/statusup/tampermonkey-modular-template/wiki/Manifesto-Modular
// ==/UserScript==

(function() {
    'use strict';

    const fluxoId = 'fluxo_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9);
    GM_setValue(fluxoId, { status: 'inicial', origem: 'meuModulo', dados: {} });

    GM_addValueChangeListener(fluxoId, (key, oldVal, newVal) => {
        if (newVal.status === 'executado') {
            alert('Ação recebida de outro módulo!');
        }
    });
})();
```

---

## 🧩 Comunicação Recomendada

| Ação                        | Método                    |
|-----------------------------|---------------------------|
| Armazenar dados             | `GM_setValue(fluxoId, dados)` |
| Ler dados                   | `GM_getValue(fluxoId)`         |
| Reagir a mudanças           | `GM_addValueChangeListener(fluxoId, callback)` |
| Enviar eventos visuais      | `window.dispatchEvent(new CustomEvent(...))` |
| Escutar eventos visuais     | `window.addEventListener(...)` |

---

## 🎨 Visual modular separado

Scripts que exibem mensagens, toasts ou alertas devem estar separados em arquivos distintos.

### Exemplo:
```js
// módulo visual
window.addEventListener('exibirAlertaBonito', e => {
  const { tipo, texto } = e.detail;
  // renderizar toast visual
});
```

---

## 🔄 Recomendações de Nomeação

- Variáveis como `fluxoId`, `dadosFluxo`, `origem`, `status`, `validado`
- Eventos customizados com prefixo: `exibirAlerta*`, `atualizarInterface*`
- Comentários explicativos onde o script **pode ser expandido**

---

## ✅ Boas Práticas

- Inclua link para o manifesto no cabeçalho do script
- Nunca dependa de estilos visuais na fase inicial
- Adicione listeners mesmo que ainda não façam nada (placeholder)
- Use `window` apenas para dados visuais ou acessos públicos intencionais

---

Essa estrutura garante modularidade, reuso e integração fluida entre múltiplos scripts.
