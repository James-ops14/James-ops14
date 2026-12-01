<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/James-ops14/James-ops14/HEAD/assets/banner-dark.svg"><img src="https://raw.githubusercontent.com/James-ops14/James-ops14/HEAD/assets/banner-light.svg" width="100%" alt="James Kinyua, full-stack developer and co-founder of JM Technologies in Nairobi, Kenya."></picture>

<p align="center">
  <a href="#featured-projects">Featured projects</a> ·
  <a href="https://github.com/James-ops14?tab=repositories">Repositories</a>
</p>

## About

I’m a Computer Science student at Multimedia University of Kenya and a co-founder of JM Technologies. I build web apps with React and TypeScript and work with PHP backends. My recent projects span education, wellbeing, and websites for local businesses.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/James-ops14/James-ops14/HEAD/assets/current-dark.svg"><img src="https://raw.githubusercontent.com/James-ops14/James-ops14/HEAD/assets/current-light.svg" width="100%" alt="Currently building: JM Technologies software studio and portfolio, and planning HAPA, a rental platform."></picture>

## Featured projects

<a href="#vital-watch"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/James-ops14/James-ops14/HEAD/assets/vital-watch-dark.svg"><img src="https://raw.githubusercontent.com/James-ops14/James-ops14/HEAD/assets/vital-watch-light.svg" width="100%" alt="Vital Watch. Mood check-ins, journaling, and streaming AI chat. React / TypeScript / Supabase"></picture></a>

<a href="#linco"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/James-ops14/James-ops14/HEAD/assets/linco-dark.svg"><img src="https://raw.githubusercontent.com/James-ops14/James-ops14/HEAD/assets/linco-light.svg" width="100%" alt="LINCO LTD. A refrigeration services website with quote requests. React / TypeScript / Netlify Functions"></picture></a>

<a href="#campusmarket"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/James-ops14/James-ops14/HEAD/assets/campusmarket-dark.svg"><img src="https://raw.githubusercontent.com/James-ops14/James-ops14/HEAD/assets/campusmarket-light.svg" width="100%" alt="CampusMarket. A student-built storefront with a persistent cart. HTML / CSS / JavaScript"></picture></a>

## Engineering notes

### Vital Watch

[Live demo](https://vital-watch-ke.lovable.app/)

<details>
<summary>How it works</summary>

The chat sends an authenticated request to a Supabase Edge Function. The function validates the conversation payload before forwarding it, and the browser displays the response as chunks arrive.

```mermaid
flowchart LR
  A["Chat interface"] --> B["Supabase Edge Function"]
  B --> C["AI gateway"]
  C -. "Response stream" .-> B
  B -. "Text chunks" .-> A
```

</details>

### LINCO LTD

[Live demo](https://lynco-refregiration.netlify.app/)

<details>
<summary>How it works</summary>

The quote form sends requests to a Netlify Function for server-side validation before Resend delivers the email. The public frontend can collect requests without holding the email provider credentials.

```mermaid
flowchart LR
  A["Quote form"] --> B["Netlify Function"]
  B --> C["Resend"]
  C --> D["Business inbox"]
```

</details>

### CampusMarket

<details>
<summary>How it works</summary>

The cart stores selected products and quantities in localStorage. When a shopper reloads the page, the storefront can restore the cart from the same browser.

```mermaid
flowchart LR
  A["Product catalog"] --> B["Cart"]
  B -- Save --> C["localStorage"]
  C -- Restore --> B
```

</details>
