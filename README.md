# 🧩 Imprimir imagem grande — ED-PRINT

Duas ferramentas web, cada uma em um único arquivo HTML, para transformar uma imagem em algo **grande no papel**. Feitas para o dia a dia da **ED-PRINT**:

| Ferramenta | Para que serve |
|---|---|
| **Imprimir imagem grande em várias folhas** (`imprimir_imagem_grande.html`) | Divide uma imagem em várias folhas A4 ou A3 para montar painéis, pôsteres e banners colando as folhas |
| **Grade para desenhar na cartolina** (`Grade para desenhar na cartolina.html`) | Coloca uma grade em centímetros sobre o desenho para copiar quadrado por quadrado na cartolina |

Tudo roda **direto no navegador**, sem instalar nada e sem enviar imagens para a internet.

---

## 🖨️ Imprimir imagem grande em várias folhas

### Funcionalidades

- **Tamanho final por número de folhas** (colunas × linhas) **ou por centímetros**.
- **Ajuste da imagem:** manter o formato original, cortar o excesso ou esticar até cobrir tudo.
- **Zoom e posição** horizontal e vertical para escolher o enquadramento.
- **Folha A4 ou A3**, em retrato, paisagem ou orientação automática.
- **Sobreposição** entre as folhas e **margem da impressora** ajustáveis (em cm).
- **Sem borda nas emendas**, para impressoras configuradas em "sem borda".
- **Marcas de corte e pontilhado de colagem**, indicando onde cortar e onde colar.
- **Número em cada folha**, com opção de deixar algumas folhas sem número.
- **Resumo automático:** tamanho final, quantidade de folhas, qualidade em dpi e **aviso quando a imagem é pequena** demais e pode ficar borrada.
- **Instruções de colagem** na tela.
- **Saída:**
  - **Imprimir / Salvar em PDF** pela janela de impressão do navegador;
  - **PNG em alta resolução (ZIP)**, na resolução original da imagem, em 300 dpi ou em 600 dpi.

### Como usar

1. Abra `imprimir_imagem_grande.html` no navegador.
2. Escolha a imagem.
3. Defina o tamanho final (folhas ou centímetros).
4. Ajuste o enquadramento e as opções da folha.
5. Clique em **Imprimir / Salvar em PDF** ou **Salvar PNG em alta resolução (ZIP)**.

> 🖨️ Na janela de impressão, use **tamanho real / 100%** (sem "ajustar à página").

### Montagem

O pontilhado fica só na folha de baixo ou da direita. Cole a folha de cima ou da esquerda sobre ele, encostando a borda no pontilhado. Se não estiver usando "sem borda nas emendas", corte antes a margem branca pelas marcas de corte.

---

## ✏️ Grade para desenhar na cartolina

### Funcionalidades

- **Tamanhos de cartolina prontos:**
  | Opção | Medida |
  |---|---|
  | Cartolina comum (a mais vendida) | 50 × 66 cm |
  | Color Set | 48 × 66 cm |
  | Cartão grande | 66 × 96 cm |
  | Papel cartão | 70 × 100 cm |
  | A3 / A2 / A1 / A0 | 29,7 × 42 até 84,1 × 118,9 cm |
  | Personalizado | qualquer medida |
- **Posição da cartolina:** automática, deitada ou em pé.
- **Margem da borda**, **tamanho do desenho** e forma de ocupar a cartolina (caber inteiro, preencher tudo ou esticar), com escolha da posição.
- **Quadrados de 2, 2,5, 5 ou 10 cm.**
- **Cor da grade:** vermelha, preta, branca, azul ou amarela.
- **Modos de imagem:**
  - colorido (original);
  - só contornos em preto e branco, com sensibilidade ajustável;
  - cores simplificadas, com quantidade de cores ajustável.
- **Medidas na cartolina:** onde o desenho começa e quanto espaço ocupa, em centímetros.
- **Passo a passo** e **zoom no quadrado**: toque em um quadrado para vê-lo ampliado.
- **PDF em tamanho real para decalcar**, em folhas A4 ou A3, com ou sem a grade.

### Como usar

1. Abra `Grade para desenhar na cartolina.html` no navegador.
2. Envie a foto do desenho e escolha o tamanho da cartolina.
3. Escolha o tamanho do quadrado, a cor da grade e o modo de imagem.
4. Marque a mesma grade na cartolina, a lápis, e copie quadrado por quadrado.
5. Se preferir decalcar, clique em **Gerar PDF para imprimir**.

> 📏 As medidas das cartolinas variam um pouco por marca. Meça a sua e use "Personalizado" se precisar.

---

## 🛠️ Tecnologias

- HTML, CSS e JavaScript puro
- [jsPDF 2.5.1](https://github.com/parallax/jsPDF) — PDF da grade para decalcar
- Canvas API — recorte, filtros de contorno e redução de cores

## 📁 Estrutura

```
Imprimir_imagem_grande---ED-PRINT/
├── imprimir_imagem_grande.html
├── Grade para desenhar na cartolina.html
└── README.md
```

## 👤 Autor

**Eduardo** — Engenheiro de Software · [@eduardohro](https://github.com/eduardohro)

Desenvolvido para uso na **ED-PRINT**.
