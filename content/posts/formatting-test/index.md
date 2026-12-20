---
title: "Formatting Test"
date: 2023-01-01T00:00:00+08:00
slug: "formatting-test"
---

This post is a sandbox for checking typography, auto-numbered headings, three-line tables, LaTeX math, and syntax-highlighted code blocks.

## Typography

Regular paragraph with **bold text**, *italic text*, ~~strikethrough~~, `inline code`, and an [external link](https://gohugo.io).

> A short blockquote to verify indentation, font style, and left border color across light and dark modes.

### Lists

- Unordered item one
- Unordered item two
  - Nested item

1. First ordered item
2. Second ordered item
3. Third ordered item

#### Deep Heading

Checking `h4` automatic numbering (`1.1.1`).

---

## Three-line Table

| Group | $n$ | Mean $\pm$ SD | $t$ | $p$ |
| :--- | ---: | ---: | ---: | ---: |
| Control | 32 | $12.40 \pm 2.15$ | — | — |
| Low dose | 30 | $14.12 \pm 2.48$ | 2.91 | 0.005 |
| High dose | 31 | $17.85 \pm 2.61$ | 9.04 | < 0.001 |

---

## LaTeX Math

Inline formula: The probability density of $X \sim \mathcal{N}(\mu, \sigma^2)$ uses $\mu$ and $\sigma^2$ with underscores preserved: $x_1, x_2, \dots, x_n$.

Display formula:

$$
f(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\left(-\frac{(x - \mu)^2}{2\sigma^2}\right)
$$

$$
\chi^2 = \sum_{i=1}^{k} \frac{(O_i - E_i)^2}{E_i}
$$

---

## Code Block

```python
import math

def normal_pdf(x: float, mu: float = 0.0, sigma: float = 1.0) -> float:
    coef = 1.0 / (sigma * math.sqrt(2.0 * math.pi))
    return coef * math.exp(-((x - mu) ** 2) / (2.0 * sigma ** 2))

if __name__ == "__main__":
    print(f"pdf(0) = {normal_pdf(0.0):.6f}")
```
