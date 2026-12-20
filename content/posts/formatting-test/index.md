---
title: "What You Should Know"
date: 2023-01-01T00:00:00+08:00
slug: "formatting-test"
---

This post is just a sandbox for checking typography, auto-numbered headings, three-line tables, LaTeX math, code blocks, and diagrams. Nothing serious here—move along if you want real content.

## Typography

Markdown supports **bold text**, *italic text*, ~~strikethrough~~, `inline code`, and an [external link](https://gohugo.io). I hope the template supports them well, too.

> Unfortunately I am not able to contact Shakespeare to write a quote for me.

### Lists

- Unordered item one (still no idea what to put here)
- Unordered item two
  - A nested item, for dramatic depth

1. Wake up
2. Regret looking at the exam schedule
3. Rebuild the blog instead

#### Deep Heading

Yes, `h4` gets automatic numbering (`1.1.1`) too. Probably overkill, but it looks good enough.

##### No way
`h5` doesn't need that.

---

## ANOVA

I think ANOVA is a very interesting name. Don't you think it is easy to say? Although **An**alysis **o**f **Va**riance is a pretty lazy way to name things.

| Source of variation | $SS$ | $df$ | $MS$ | $F$ | $p$ |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Between groups | 468.20 | 2 | 234.10 | 40.36 | < 0.001 |
| Within groups | 522.00 | 90 | 5.80 | — | — |
| Total | 990.20 | 92 | — | — | — |

---

## LaTeX formulas

The probability density of $X \sim \mathcal{N}(\mu, \sigma^2)$ uses $\mu$ and $\sigma^2$ with underscores preserved: $x_1, x_2, \dots, x_n$. But who cares about the following formulas?

$$
f(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\left(-\frac{(x - \mu)^2}{2\sigma^2}\right)
$$

$$
\chi^2 = \sum_{i=1}^{k} \frac{(O_i - E_i)^2}{E_i}
$$

We just use statistical software.

---

## Some code

People with AI won't write code anymore. Including me.

```python
import math

def normal_pdf(x: float, mu: float = 0.0, sigma: float = 1.0) -> float:
    coef = 1.0 / (sigma * math.sqrt(2.0 * math.pi))
    return coef * math.exp(-((x - mu) ** 2) / (2.0 * sigma ** 2))

if __name__ == "__main__":
    print(f"pdf(0) = {normal_pdf(0.0):.6f}")
```

---

## How to put an elephant into a fridge

```mermaid
flowchart LR
    A[Open the fridge] --> B[Put the elephant in]
    B --> C[Close the fridge]
```
