# Triade — Brand Spec (extracted from 2019 identity by Superliga66 + 2025 catalog)

## Company
- Legal name: Tríade Análise de Sistemas Ltda.
- Brand: **triade** (always lowercase in wordmark)
- Tagline: **UMA REDE DE SOLUÇÕES**
- Founded: 1994 — focus on Debian/Linux + open source since 2001
- HQ: Av. Coremas, 530 — Centro, João Pessoa/PB — 58013-430
- Phones: (83) 3578-3153 · (83) 99974-3153
- Email: cl@triade.net.br
- Site: www.triade.net.br
- Reach: 200+ clients, 16 Brazilian states
- Partners: Red Hat, Check Point, WatchGuard, Trend Micro

## Brand symbolism
Logo = a seashell ("concha") abstracted in three stacked planes — represents the
three operating system worlds Triade supports (Linux, Windows, proprietary).
Conveys modernity, evolution, technology, harmony, balance. The name itself
(tríade = "set of three") reinforces this triad.

## Color tokens (OKLch, derived from the 2019 identity CMYK swatches)
```css
:root {
  /* Brand */
  --bg:        oklch(20% 0.06 260);     /* deep navy — primary canvas */
  --bg-deep:   oklch(15% 0.06 260);     /* darker navy for layered surfaces */
  --surface:   oklch(100% 0 0);         /* white panel */
  --fg:        oklch(96% 0.01 90);      /* near-white text on navy */
  --fg-dark:   oklch(20% 0.06 260);     /* navy text on light */
  --muted:     oklch(72% 0.03 260);     /* muted body on navy */
  --border:    oklch(30% 0.05 260);     /* hairline on navy */

  /* Accent gradient (3 ambers, ordered light → deep) */
  --accent-1:  oklch(86% 0.16 90);      /* bright yellow  ~#FFD23B */
  --accent-2:  oklch(78% 0.16 75);      /* warm gold      ~#F2A427 */
  --accent-3:  oklch(62% 0.13 70);      /* dark gold      ~#A6803F */
  --accent:    var(--accent-2);          /* default CTA */

  /* Status */
  --success:   oklch(70% 0.15 145);
  --warning:   var(--accent-1);
  --danger:    oklch(60% 0.20 25);
}
```

## Typography
- Display: rounded geometric sans, lowercase (similar to **Nunito**, **Quicksand**,
  or **Comfortaa**). Body weight for headlines, never all-caps.
- Body: clean humanist sans (system stack OK: SF Pro Text / Inter as fallback).
- Mono (technical specs, IPs, code, command lines): JetBrains Mono / IBM Plex Mono.

```css
:root {
  --font-display: 'Nunito', 'Quicksand', -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
  --font-body:    -apple-system, BlinkMacSystemFont, 'Inter', 'SF Pro Text', system-ui, sans-serif;
  --font-mono:    'JetBrains Mono', 'IBM Plex Mono', ui-monospace, Menlo, monospace;
}
```

## Layout posture
- Default canvas = deep navy. Light/white sections used as deliberate contrast
  blocks (case studies, tables, technical detail).
- Accent budget per screen: **one** gold accent at most twice (eyebrow + CTA).
  Triple gold only inside the logomark and one signature "concha" decorative
  element per page.
- Photography: datacenter / racks / cabling / engineers at terminals. Tint with
  navy duotone overlay when used as hero background (echoes 2019 identity).
- No shadows. Hairline borders only (`1px solid var(--border)`).
- Radii: 8–12px on cards, 999px on tags, 0 on dividers.
- Numerics tabular (`font-variant-numeric: tabular-nums`).

## Voice
- Sober, technical, confident. PT-BR.
- Specific tech names allowed and welcome (Debian, K8s, pfSense, Check Point).
  Avoids marketing buzzwords ("inovador", "soluções 360", "transformação
  digital") — the catalog speaks like an engineer.

## Service architecture (use as IA backbone for the site)
1. **Gerência e Monitoramento de TI** — 3 tiers: Básica, Padrão, Avançada.
2. **Implantação de Servidores e Redes** — Windows Server, Debian/Ubuntu/RHEL,
   virtualização (vSphere, XCP-ng, Hyper-V, Xen), VPNs, Apache, Postfix,
   bancos (Oracle, SQL Server, PostgreSQL, MariaDB, Firebird), AD/File Server.
3. **Computação em Nuvem & Migração de Hypervisors** — workloads cloud em DCs
   (Telebrás), virtualização (XCP-ng, Hyper-V, Proxmox, Xen), SGBDs, containers
   (Docker, Kubernetes), migração entre formatos de VM.
4. **Segurança da Informação** — firewalls (netfilter, pfSense, Check Point),
   análise de risco, hardening, VPNs, filtragem Internet.
5. **Consultoria** — PDTI/PETI, dimensionamento WAN, planos de endereçamento
   IP, auditoria de redes locais/WAN/Wi-Fi.

## Client list (use real names — no filler)
Atavarejo Lima · BeHOH Soluções para Eventos · Bitssoft · Cinte Telecomunicações
· Colégio Lourdinas · Colégio IE · COMSEDER (Cooperativa Médica) · Elmar
Informática · EMCASA (Embalagens Flexíveis) · IM Martins Construções Elétricas
· Nordesa Comércio · NTSec · Polpa de Frutas Ideal · Tribunal Regional Eleitoral
PB · TS7 Contabilidade · Ultra Distribuidora

## Anti-patterns (do NOT do)
- No purple/violet gradients.
- No emoji feature icons.
- No "stat slop" ("10× mais rápido", "99,9% uptime") sem fonte real.
- No bege/peach/pink AI canvas — sempre navy + amarelo da marca.
- No Inter as display face — usar geométrico arredondado (Nunito/Quicksand).
- No serif (a identidade é 100% sans).
