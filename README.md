# Conditional Co-Ablation: Recovering Self-Repair Backups in Transformer Circuits

[Project page](https://gongzhiren.github.io/Conditional-Co-Ablation-website/) · [Paper](https://arxiv.org/abs/2607.01940) · [Code](https://github.com/GongZhiren/Conditional-Co-Ablation) · [Tutorial](https://gongzhiren.github.io/Conditional-Co-Ablation-website/tutorial.html)

CoAx identifies backup components that compensate for a missing primary circuit. The site uses static HTML, CSS and JavaScript, with KaTeX loaded from a CDN for equations.

## Local preview
```bash
python3 -m http.server 8000   # then open http://127.0.0.1:8000
```

## Deployment

The [Pages workflow](.github/workflows/pages.yml) publishes updates from `main`.

## Layout

```
index.html    structure + content (KaTeX for equations, via CDN)
tutorial.html the narrated video tour, with chapter links
style.css     styling (Inter / Newsreader / JetBrains Mono, blue accent #2e6fb0)
app.js        interactions: scroll-spy, reveal-on-scroll, stat counters, figure lightbox
assets/       paper figures (PNG), tutorial video + captions
```
