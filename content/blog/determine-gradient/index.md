---
title: "Is this a gradient?"
date: 2026-12-18T21:43:06-06:00
draft: true
---
{{< katex >}}

I stumbled upon this method to determine if a function is a gradient of another function which I thought was quite neat, with a geometric intepretation as well! This is a simple extension of the well-known converse of the [gradient theorem](https://en.wikipedia.org/wiki/Gradient_theorem) but I am proud enough of coming up with it independently that I'd like to jot it down :)

**Question.** Given a function \\(G: \mathbb{R}^n \to \mathbb{R}^n\\), is \\(G\\) the gradient of some smooth potential function \\(\Phi: \mathbb{R}^n \to \mathbb{R}\\)? That is, does \\(G\\) satisfy \\(\nabla\Phi = G\\) for some smooth \\(\Phi\\)?

We will show that if \\(\mathrm{curl}~G = \mathbf{0} \\), then there exists some \\(\Phi\\) such that \\(\nabla\Phi = G\\).



