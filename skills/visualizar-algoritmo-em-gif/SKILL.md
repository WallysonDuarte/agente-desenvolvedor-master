---
name: visualizar-algoritmo-em-gif
description: Criar visualizacoes passo a passo de algoritmos e estruturas de dados em GIF, ASCII ou SVG animado — para documentacao, ensino ou debugging visual de logica complexa.
---

# Visualizar Algoritmo em GIF

## Quando usar

Precisar explicar como um algoritmo funciona (para o time, para documentacao, para o cliente),
debugar uma logica de ordenacao, busca ou arvore que "parece certa mas nao funciona",
criar material de onboarding tecnico, ou preparar uma apresentacao tecnica que precisa
ir alem de texto e pseudocodigo.

Baseado no projeto **LeetCodeAnimation** (20k+ estrelas) e praticas de visualizacao
educacional de algoritmos.

## Metodos disponiveis

### Metodo 1: GIF com Python (manim-lite ou pycairo)

**Usando `manim`** (a biblioteca do 3Blue1Brown):

```bash
pip install manim
```

```python
# arquivo: visualizar_bubble_sort.py
from manim import *

class BubbleSortVisualizacao(Scene):
    def construct(self):
        arr = [5, 2, 8, 1, 9, 3]
        barras = VGroup(*[
            Rectangle(height=v * 0.5, width=0.6, fill_color=BLUE, fill_opacity=0.8)
                .shift(RIGHT * (i * 0.8 - 2))
            for i, v in enumerate(arr)
        ])
        self.play(Create(barras))
        
        for i in range(len(arr)):
            for j in range(len(arr) - i - 1):
                if arr[j] > arr[j + 1]:
                    self.play(
                        barras[j].animate.set_color(RED),
                        barras[j+1].animate.set_color(RED),
                        run_time=0.3
                    )
                    barras[j], barras[j+1] = barras[j+1], barras[j]
                    self.play(
                        barras[j].animate.shift(RIGHT * 0.8),
                        barras[j+1].animate.shift(LEFT * 0.8),
                        run_time=0.4
                    )
                    self.play(
                        barras[j].animate.set_color(BLUE),
                        barras[j+1].animate.set_color(BLUE),
                        run_time=0.2
                    )
                    arr[j], arr[j+1] = arr[j+1], arr[j]
        
        self.play(barras.animate.set_color(GREEN))
        self.wait(1)
```

```bash
# Gerar GIF
manim -ql --format gif visualizar_bubble_sort.py BubbleSortVisualizacao
```

### Metodo 2: ASCII art no terminal (zero dependencias)

Para documentar em markdown, wiki ou README:

```python
import time

def visualizar_insertion_sort(arr):
    """Visualiza insertion sort passo a passo em ASCII"""
    
    def render(arr, atual=-1, comparando=-1, inserido=-1):
        """Renderiza uma linha do estado atual"""
        barras = []
        for i, v in enumerate(arr):
            char = '█' if i == inserido else ('▒' if i == comparando else ('░' if i == atual else '▓')
            barras.append(f"[{char * v}]")
        return ' '.join(barras) + f"  arr={arr}"
    
    print(f"Array inicial: {arr}\n")
    
    for i in range(1, len(arr)):
        chave = arr[i]
        j = i - 1
        print(f"\n--- Passo {i}: inserindo {chave} ---")
        
        while j >= 0 and arr[j] > chave:
            print(render(arr, atual=i, comparando=j))
            arr[j + 1] = arr[j]
            j -= 1
        
        arr[j + 1] = chave
        print(render(arr, inserido=j+1))
    
    print(f"\nOrdenado: {arr}")

visualizar_insertion_sort([5, 2, 8, 1, 9, 3])
```

### Metodo 3: SVG animado inline (para markdown/documentacao web)

```python
import svgwrite

def gerar_svg_bubble_sort(arr, nome_arquivo="bubble_sort.svg"):
    """Gera SVG com cada passo do bubble sort como frame de animacao"""
    frames = []
    arr_copia = arr.copy()
    
    for i in range(len(arr_copia)):
        for j in range(len(arr_copia) - i - 1):
            frames.append({'arr': arr_copia.copy(), 'comparando': (j, j+1)})
            if arr_copia[j] > arr_copia[j+1]:
                arr_copia[j], arr_copia[j+1] = arr_copia[j+1], arr_copia[j]
    frames.append({'arr': arr_copia.copy(), 'comparando': None})
    
    largura = len(arr) * 60 + 20
    altura = max(arr) * 20 + 60
    
    dwg = svgwrite.Drawing(nome_arquivo, (largura, altura))
    
    for frame_idx, frame in enumerate(frames):
        g = dwg.add(dwg.g(id=f"f{frame_idx}", 
                          display="none" if frame_idx > 0 else "block"))
        
        for i, v in enumerate(frame['arr']):
            cor = "#ef4444" if frame['comparando'] and i in frame['comparando'] else "#3b82f6"
            x = i * 60 + 10
            h = v * 15
            y = altura - h - 30
            
            g.add(dwg.rect((x, y), (50, h), fill=cor, rx=4))
            g.add(dwg.text(str(v), insert=(x+25, y-5),
                          text_anchor="middle", font_size="14px"))
        
        # Texto do passo
        g.add(dwg.text(f"Passo {frame_idx+1}/{len(frames)}",
                      insert=(10, 20), font_size="12px", fill="#6b7280"))
    
    # Script de animacao
    script = f"""
    var frames = {len(frames)}, current = 0;
    var ids = [{','.join([f'"f{i}"' for i in range(len(frames))])}];
    setInterval(function() {{
      document.getElementById(ids[current]).style.display = 'none';
      current = (current + 1) % frames;
      document.getElementById(ids[current]).style.display = 'block';
    }}, 600);
    """
    dwg.add(dwg.script(type="text/javascript", content=script))
    dwg.save()
    print(f"SVG gerado: {nome_arquivo}")
```

## Templates prontos por algoritmo

```python
# Arvore binaria de busca (inserir, buscar, deletar)
# Grafo BFS/DFS com fila/pilha visualizada
# Hash table com colisao e chaining
# Merge sort com divisao e conquista
# Quicksort com pivot highlighted
# Binary search com bounds se movendo
```

## Repositorios de referencia com GIFs prontos

Para usar GIFs ja prontos em documentacao:

- **LeetCodeAnimation**: https://github.com/MisterBooo/LeetCodeAnimation
  Mais de 75 algoritmos com GIFs passo a passo prontos para usar.
  Uso: baixar o GIF da pasta `10.Sort`, `11.Queue`, etc. e usar em README/wiki.

- **algorithm-visualizer**: https://algorithm-visualizer.org
  Interativo no navegador, nao precisa instalar nada.
  
- **visualgo.net**: https://visualgo.net
  Visualizacoes de grafos e algoritmos complexos.

## Embeder na documentacao

**Em README.md do GitHub:**
```markdown
## Como funciona o Bubble Sort

![Bubble Sort](docs/bubble-sort.gif)

*Cada par de elementos adjacentes e comparado; o maior sobe para o final a cada passada.*
```

**Em wikis e Confluence:**
1. Converter o GIF para MP4 (menor, melhor para wikis)
2. Usar o formato nativo de video da plataforma
3. Colocar legenda descrevendo os frames principais

## Checklist

- [ ] Algoritmo escolhido tem logica clara para representar por frames
- [ ] Cores: verde = ordenado/encontrado, vermelho = comparando/visitado, azul = neutro
- [ ] Legenda em cada frame indicando o passo atual
- [ ] Animacao nao e rapida demais (minimo 400ms por frame para o olho acompanhar)
- [ ] Resultado final (array ordenado, no encontrado etc.) destacado no ultimo frame

## Pronto quando

A animacao mostra todos os passos do algoritmo sequencialmente, com cores indicando
quais elementos estao sendo operados e o estado final claramente visivel. Uma pessoa
sem contexto consegue entender a logica so assistindo.
