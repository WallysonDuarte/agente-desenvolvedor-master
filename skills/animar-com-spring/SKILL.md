---
name: animar-com-spring
description: Implementar animacoes com fisica spring (mola) em CSS, React/Framer Motion ou JavaScript puro com Popmotion — animacoes que parecem fisicamente reais, com inertia e overshoot natural.
---

# Animar com Spring

## Quando usar

Qualquer animacao que precisa parecer natural e fisica: menu que abre com bounce,
card que e arrastado e largado, elemento que encaixa no lugar, tooltip que aparece
com energia, ou qualquer transicao que parece robotica com `ease` padrao.

Spring e o padrao em apps premium: iOS, Android, macOS e Figma usam spring physics
em quase todas as animacoes de UI.

## O conceito

Uma animacao spring simula uma mola com dois parametros:
- **stiffness (rigidez):** quanto a mola puxa de volta — alto = rapido e firme
- **damping (amortecimento):** quanta resistencia existe — baixo = mais bounce

Resultado: o elemento vai alem do destino (overshoot) e volta, como um objeto real com
massa e elasticidade.

## Opcao 1: CSS Puro (sem dependencias)

```css
/* Spring via cubic-bezier que simula overshoot */
.elemento {
  transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  /*                                       ^spring overshoot^ */
}

/* Variantes */
.spring-suave  { transition: transform 0.5s cubic-bezier(0.34, 1.20, 0.64, 1); }
.spring-medio  { transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); }
.spring-energico { transition: transform 0.3s cubic-bezier(0.34, 1.80, 0.64, 1); }
```

**Limitacao:** CSS cubic-bezier nao suporta spring real (sem velocidade inicial
configuraavel). Para casos simples de hover e toggle, e suficiente.

## Opcao 2: Popmotion (JS puro, ~9 KB)

Instalar: `npm install popmotion`

```js
import { animate } from "popmotion";

// Animar posicao com spring
animate({
  from: 0,
  to: 200,
  type: "spring",
  stiffness: 300,
  damping: 25,
  onUpdate: (value) => {
    element.style.transform = `translateX(${value}px)`;
  },
});

// Animar cor com spring
animate({
  from: { r: 255, g: 100, b: 0 },
  to: { r: 0, g: 100, b: 255 },
  type: "spring",
  stiffness: 200,
  damping: 20,
  onUpdate: ({ r, g, b }) => {
    element.style.background = `rgb(${r},${g},${b})`;
  },
});
```

**Parametros spring do Popmotion:**
| Parametro | Descricao | Valor tipico |
|---|---|---|
| `stiffness` | Forca da mola | 100-500 |
| `damping` | Amortecimento | 10-40 |
| `mass` | Massa do objeto | 0.5-2 |
| `velocity` | Velocidade inicial | 0 (default) |
| `restDelta` | Precisao de parada | 0.5 |

## Opcao 3: Framer Motion (React)

Instalar: `npm install framer-motion`

```tsx
import { motion } from "framer-motion";

// Basico
function Componente() {
  return (
    <motion.div
      animate={{ x: 200, scale: 1.1 }}
      transition={{ type: "spring", stiffness: 300, damping: 25 }}
    />
  );
}

// Com estado (toggle)
const [aberto, setAberto] = useState(false);
<motion.div
  animate={{ height: aberto ? "auto" : 0, opacity: aberto ? 1 : 0 }}
  transition={{ type: "spring", stiffness: 400, damping: 30 }}
/>

// Hover com spring
<motion.button
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.97 }}
  transition={{ type: "spring", stiffness: 400, damping: 17 }}
>
  Clique
</motion.button>
```

## Presets por caso de uso

```js
// Menus e dropdowns
const springMenu = { type: "spring", stiffness: 350, damping: 25 };

// Modais e sidebars
const springModal = { type: "spring", stiffness: 300, damping: 30, mass: 0.8 };

// Botoes e interacoes imediatas
const springBotao = { type: "spring", stiffness: 500, damping: 20 };

// Notificacoes e toasts
const springToast = { type: "spring", stiffness: 400, damping: 22, velocity: 2 };

// Drag e drop
const springDrop = { type: "spring", stiffness: 200, damping: 25, mass: 1.2 };
```

## Acessibilidade

```css
/* Respeitar preferencia por movimento reduzido */
@media (prefers-reduced-motion: reduce) {
  .spring-elemento {
    transition: opacity 0.2s ease;
    /* Remover animacoes de transform/scale */
  }
}
```

```js
// No JS: checar a preferencia antes de aplicar spring
const prefereReducao = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
const transitionConfig = prefereReducao
  ? { duration: 0.2 }
  : { type: "spring", stiffness: 300, damping: 25 };
```

## Checklist

- [ ] Spring com stiffness e damping adequados ao contexto (nao so os defaults)
- [ ] `prefers-reduced-motion` respeitado — spring desligado ou instant quando ativo
- [ ] Nenhum spring em animacao de scroll infinita (causa nausea)
- [ ] Overshoot nao ultrapassa os limites visuais do componente pai
- [ ] Testar em dispositivo lento (Chrome DevTools CPU 4x slowdown)

## Pronto quando

A animacao parece que o elemento tem peso — ao chegar no destino ele ultrapassa
levemente e retorna, sem parecer mecanico. `prefers-reduced-motion` ativado
continua funcional (sem animacao ou com fade instantaneo).
