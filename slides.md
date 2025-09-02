---
theme: slidev-theme-galaxy
colorSchema: dark
themeConfig:
  title: State of (Gen)AI 2025
  github: datarootsio
  linkedin: murilo-cunha
title: State of (Gen)AI 2025
addons:
  - slidev-component-spotlight
  - slidev-addon-rabbit
transition: fade-out
info: |
  ## The state of (Gen)AI in 2025
drawings:
  persist: false
mdc: true
favicon: 'https://raw.githubusercontent.com/datarootsio/slidev-theme-dataroots/main/components/assets/symbol-rainbow.png'
titleTemplate: '%s'
layout: intro
hide_toc: true

---

# The Gen and the AI
The state of (Gen)AI in 2025

---
layout: image-right
image: ai-eng-walk.png
hide_toc: true
---

# Agenda

<br/><br/>

1. Intro Dataroots & me
2. Where it started
3. Where it went
4. Where we are
5. Use cases
6. Where are we going?
7. Closing thoughts

---
layout: image
image: /your_partner.svg
title: Intro
---

<!--From template slide-->

---
layout: image
image: /intro_dataroots.svg
hide_toc: true
---

<!-- From template slide -->

---
hide_toc: true
---

# About me

::left::

- 🇧🇷 → 🇧🇪: Brazilian @ Belgium
- 🤓 B.Sc. in Mechanical Engineering @PNW
- 👨‍🎓 M.Sc. in Artificial Intelligence @KUL
- <img src="https://www.gend.co/hs-fs/hubfs/gcp-logo-cloud.png?width=730&name=gcp-logo-cloud.png" inline-block h-4/> Professional Data & ML Engineer
- <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/Amazon_Web_Services_Logo.svg/1024px-Amazon_Web_Services_Logo.svg.png" inline-block p-1 h-5 /> Machine Learning Specialty
- <img src="https://upload.wikimedia.org/wikipedia/commons/8/80/HashiCorp_Logo_no_text.png" inline-block filter invert h-5/> Terraform Associate
- <img src="https://www.astronomer.io/monogram/astronomer-monogram-RGB-600px.png" inline-block h-5/> DAG Authoring & Airflow
- <img src="https://appsembler.com/wp-content/uploads/2022/02/bug-sno-blue.png" inline-block h-5/> SnowPro Core
- <img src="https://cdn.worldvectorlogo.com/logos/prefect-1.svg" inline-block m-1 h-5/> Prefect Associate
- 🤪 Fun facts: 🐍, 🦀, 🐓
- 🫂 Python User Group & PyData Belgium <img src="https://dataroots.io/branding/pyug-logo/python-ugb-logo.png" inline-block h-5 animate-spin/> <img src="https://pydata.org/global2022/wp-content/uploads/2022/03/cropped-PyData_logo_ICON.png" inline-block h-5 animate-spin/>
- 🎙️ Datatopics & Monkey Patching Podcast <img src="https://storage.buzzsprout.com/variants/eqfwl9pk54qv75liqcsfiw7uqofc/b49cbe86cb411762753e730c58953bb88ad958a9d657212c074729b6f04e5463.jpg" h-6 rounded inline animate-bounce><img src="https://img.transistor.fm/Vnb5waaDNAAuuk2Tz63Ju8j8mcWJ9Pu8hOx59Fvy3GI/rs:fill:0:0:1/w:800/h:800/q:60/mb:500000/aHR0cHM6Ly9pbWct/dXBsb2FkLXByb2R1/Y3Rpb24udHJhbnNp/c3Rvci5mbS8xYmMx/MmUyODMzMTM2NWVh/YjAyOGU2NWI4MWVm/MTM4ZS5wbmc.webp" h-6 rounded inline animate-bounce>
- 🤖 Head of Tech @ <img src="https://www.vaia.be/files/partners-organisers/_960x175_crop_center-center_61_line/dataroots_logo.png" inline-block h-5/>

::right::

<img src="https://media.licdn.com/dms/image/v2/D4E03AQHHcVGQuVZbEg/profile-displayphoto-shrink_800_800/profile-displayphoto-shrink_800_800/0/1709804501830?e=1759363200&v=beta&t=_jhypNGTiyNTlKXy4zd8wSYMkO4Nim6e_ZhF0WFfi2M" rounded-full shadow h-80 mx-10 />

<style>
li:not(li:first-child) {
  margin-top: 0;
}
</style>

---

# Where it started

<div class="flex justify-center items-center h-4/5">
  <img src="/ml_map.svg" alt="ML Map" h-110 />
</div>

---

# Where it went

::left::
<v-click>
<img src="/nn_3b1b.gif" alt="NN 3b1b" rounded-xl shadow mr-3/>
</v-click>

<br/>
<br/>

::right::

<v-click>
<img src="https://miro.medium.com/v2/resize:fit:1400/1*j8iQiYiplvDuxYGSqClSbw.gif" alt="xformer" rounded-xl shadow m-3 />
</v-click>
<v-click>
<img src="https://jalammar.github.io/images/transformer-ber-ulmfit-elmo.png" alt="RNNs" rounded-xl shadow m-3 />
</v-click>

::bottom::

<v-click>
<img src="https://whatisai.sirv.com/WP_whatisai.co.uk/2025/01/deepseek-ai.webp" alt="deepseek" class="rounded-full shadow absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 z-50 h-90 bg-slate-2 p-2" />
</v-click>

---

# Where we are


::left::
<v-click>
<img src="https://substackcdn.com/image/fetch/$s_!aHqo!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5280089e-8989-45d7-8194-93396b25557d_613x152.gif" rounded-xl shadow m-3 h-20 />
</v-click>
<v-click>
<img src="https://cdn.openai.com/API/docs/images/function-calling-diagram-steps.png" rounded-xl shadow m-3 h-80 />
</v-click>

::right::

<v-click>

`"Agents are models using tools in a loop"`
<div w-64 h-40 overflow-hidden rounded-xl>
  <img src="https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F58d9f10c985c4eb5d53798dea315f7bb5ab6249e-2401x1000.png&w=3840&q=75" alt="Description" class="w-full h-full object-cover">
</div>
</v-click>

<v-click>
<img src="https://framerusercontent.com/images/rSXmjq3UzNofWwa1DRj1Yok3qg.gif" rounded shadow m-3 h-50/>
</v-click>

<v-click>
<img src="https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/image2.original_6xqVyTd.jpg" rounded shadow h-30 absolute top-90/>
</v-click>

---
hide_in_toc: true
---

# Where we are

<div class="flex flex-wrap items-center gap-4 justify-center">

  <v-click>
  <div class="bg-black rounded-lg p-2 shadow-lg w-80">
    <div class="flex items-center mb-3">
      <div class="flex space-x-2">
        <div class="w-2 h-2 rounded-full bg-red-500"></div>
        <div class="w-2 h-2 rounded-full bg-yellow-500"></div>
        <div class="w-2 h-2 rounded-full bg-green-500"></div>
      </div>
    </div>
    <div class="bg-[rgb(20,20,19)] p-3 rounded">
      <img src="https://miro.medium.com/v2/resize:fit:1400/0*KAIEhgUnH-2uw_l9.png" alt="AI Applications" class="rounded shadow h-40" />
    </div>
  </div>
  </v-click>

  <v-click>
  <video src="https://deepmind.google/api/blob/website/media/genie_environmental_consistency_1_iNVUBuv.mp4" autoplay muted loop class="rounded-xl shadow h-48" />
  </v-click>

  <v-click>
  <img src="https://upload.wikimedia.org/wikipedia/en/thumb/a/aa/Microsoft_Copilot_Icon.svg/800px-Microsoft_Copilot_Icon.svg.png" class="h-48 rounded-xl shadow" />
  </v-click>

  <v-click>
  <video src="https://packaged-media.redd.it/wgs1xnfaq0kf1/pb/m2-res_1080p.mp4?m=DASHPlaylist.mpd&v=1&e=1756400400&s=bec6a2a335aeefbdaeb800d34c622156aa4ef787" autoplay muted loop class="rounded-xl shadow h-48" />
  </v-click>

  <v-click>
  <img src="https://www-cdn.anthropic.com/images/4zrzovbb/website/33ddc751e21fb4b116b3f57dd553f0bc55ea09d1-1000x1000.svg" class="h-48 bg-[rgb(204,104,94)] rounded-xl"/>
  </v-click>
</div>


---

# Use case #1 - car configurator

<br/>

<Conversation :messages="[
  { sender: 'left', text: 'Hi! I can help you configure your vehicle.', avatar: 'https://raw.githubusercontent.com/datarootsio/genai-2025-lt/main/public/assistant.svg' },
  { sender: 'right', text: 'Great! I want a family friendly and eco-friendly car.', avatar: 'https://raw.githubusercontent.com/datarootsio/genai-2025-lt/main/public/user.svg' },
  { sender: 'left', text: 'I can help with that! Let me check our available options...', avatar: 'https://raw.githubusercontent.com/datarootsio/genai-2025-lt/main/public/assistant.svg' },
  { sender: 'right', text: 'Thanks! Do you it on a different brand?', avatar: 'https://raw.githubusercontent.com/datarootsio/genai-2025-lt/main/public/user.svg' }
]" />


---

# Use case #1 - car configurator

```mermaid
flowchart LR
  A[Query] --> B{Intent}
  B -->|"Discover options"| C[Update discovery criteria]
  B -->|"Configure"| D[Update config criteria]
  C --> E[Discovery SQL]
  D --> F[Configuration SQL]
  E -.-> Data(Parquet dataset):::orange
  F -.-> Data
  E --> G[Generate options]
  F --> H[Propose configuration]
  G --> R[Response]
  H --> R[Response]
  R -.->|"Write/load session"| A
  style Data fill:#ff8c00,stroke:#333,stroke-width:4px
```

::left::

## Dataset challenges

<br/>

- Integrating different systems
- Lack of standardization on properties
- Lack of support for batch operations
- Subjective properties

::right::

## AI behavior challenges

<br/>

- What if we want to compare models?
- What if we reuse the same chat?
- What if we want to customize the existing configuration?
- ...?

---

# Use case #2 - Insurance claims handling


<video autoplay loop muted class="rounded-lg shadow-lg h-2/3" playbackRate="2">
  <source src="/aai-claims.mov" type="video/mp4">
  Your browser does not support the video tag.
</video>


<v-click>
<img src="/aai-graph.png" class="absolute top-20 right-12 w-2/3 rounded-lg shadow-lg z-10" />
</v-click>


---

# Where am I & where are we going?

<div class="flex">
  <div class="w-2/3">
    <br/>
    <img src="/ai-eng.png" h-90 rounded-xl />
  </div>
  <div class="w-1/3">
  <br/><br/><br/>
  <v-clicks>
  
  - Software, Cloud, Arch, ...
  - ~~Prompt~~ <carbon-arrow-right/> Context engineering
  - Human-in-the-loop
  - Real time data flows
  -  GenAI Ops
  -  Data quality
  - "GenAI glue" <carbon-link/>
  - "Anti-fragility"
  - Probabilistic data platforms

  </v-clicks>
  </div>
</div>

<!--
- software - rest apis
- genai ops -> monitoring, versioning, evaluation

 -->

---
layout: cover
hide_in_toc: true
---

<div class="p-20">

## <carbon-quotes/>
## Just as electricity transformed almost everything 100 years ago, today I actually have a hard time thinking of an industry that I don't think AI will transform in the next several years.
## <carbon-quotes class="rotate-180"/>
<div class="text-right">- Andrew Ng</div>

</div>

---
layout: image-left
image: ai-eng-commute.png
hide_in_toc: true
---

# Thank you!

<carbon-arrow-right/> Let's continue the conversation!
<br/>

<span><carbon-email /> bizdev@dataroots.io </span>
<br/>

<img src="/li_qr.jpeg" rounded-xl shadow h-60/>

