# ServiceAi portfolio

**business, made effortless**

I'm Brandon Cambron, Founder & CEO of ServiceAi. I build websites, internal software, automations, AI agents, and native apps for businesses. These 30 selections show the work from intake and operations to the interface customers use.

[Browse the 30 builds](#selected-work) · [See app screenshots](#screenshots) · [Try the demo scenarios](demos/README.md) · [Peerlist](https://peerlist.io/serviceaihq)

## Featured work

- **Event Production Workflow** turns production inputs into a structured run of show and flags what the crew still needs. [Walk through a sample agenda](demos/README.md#run-of-show)
- **AI Visibility Audit** checks site evidence and runs an AI recall probe, then organizes the findings into a scorecard. [See an example scorecard](demos/README.md#ai-visibility-audit)
- **DualCam** brings front and rear iPhone cameras into an OBS workflow. [See the native interface](#screenshots)
- **Body Ops** connects workout planning and tracking to a native iPhone client and a scheduling backend. [See a scheduling example](demos/README.md#workout-scheduler)

## Screenshots

Screenshots come from release, listing, or test captures in the implementation repositories. Click any image to see it at full size.

<p>
  <a href="media/dualcam-live.jpg"><img src="media/dualcam-live.jpg" alt="DualCam camera controls" width="180"></a>
  <a href="media/kapture-library.jpg"><img src="media/kapture-library.jpg" alt="Kapture library" width="180"></a>
  <a href="media/body-ops-workout.jpg"><img src="media/body-ops-workout.jpg" alt="Body Ops workout screen" width="180"></a>
  <a href="media/sidescreen-showcase.jpg"><img src="media/sidescreen-showcase.jpg" alt="Sidescreen showcase" width="180"></a>
</p>

<p>
  <a href="media/dualcam-prompter.jpg"><img src="media/dualcam-prompter.jpg" alt="DualCam prompter" width="180"></a>
  <a href="media/kapture-search.jpg"><img src="media/kapture-search.jpg" alt="Kapture search results" width="180"></a>
  <a href="media/penfire-words.jpg"><img src="media/penfire-words.jpg" alt="Penfire vocabulary settings" width="390"></a>
</p>

## Selected work

The client work, product builds, and prototypes below are labeled by type. Project descriptions are based on implementation repositories. Demo inputs are fictional.

### Client builds, websites, and operations

| Project | Type | What it does | Implementation |
| --- | --- | --- | --- |
| **Event Production Workflow** | Client build | Turns production inputs into structured cues and highlights missing details. | Python document adapter and run-of-show engine, plus a JavaScript hub API. |
| **Tour Ticket Operations** | Client prototype | A ticket-count and settlement workspace for reconciling allocations and checking gross-to-net without publishing tour data. | Client dashboard, ticket and settlement models, and a separate white-label presentation. |
| **Arbor Vitae Wellness** | Client website + agent | A clinic content site with condition pages and a visitor question assistant. | Static HTML and dedicated assistant endpoints with a separate database schema. |
| **JJ Stuff** | Client commerce build | A storefront with product browsing, checkout, and tooling for preparing product images. | WordPress theme and a Python photo-cutout service. |
| **Mesa Valley Marketing** | ServiceAi venture website | A studio site with publishing workflows and a contact pipeline. | WordPress theme plus a server-side delivery module and publishing scripts. |
| **Golden Blade** | Client website | A barbershop site with its service and cut catalog presented visually. | Static HTML with optimized WebP portfolio assets. |
| **Roofing Quote Workflow** | Website concept | A roofing website concept with a service-area check and quote intake. | React/Vite interface plus server-side location and estimate validation. |
| **Earth Sign LA** | Client website | A plant-care and styling site with service navigation and inquiry UI. | React site and a matching WordPress theme. |
| **Watch Dealer Staff** | iOS prototype | An iPhone workspace for watch intake, review, stock, and approvals. The portfolio uses a generic project name. | Native SwiftUI screens and workflow models. |
| **ServiceAi Booking** | Scheduling platform | A practice scheduling system with appointment administration and reminders. | FastAPI, server-rendered templates, PostgreSQL, and background reminder jobs. |
| **Post by ServiceAi** | Commerce product concept | A product concept for turning a shop photo into a draft listing and social promotion. | Build scripts and interaction wireframes in the source repository. Product status is concept. |
| **Tractline** | Real estate data tool | Property research for foreclosure, lien, and bank-owned records. | Record matching and search workflows with separate source-data processing. |
| **Dermalab / Dermalins** | Clinic software prototype | A guided photo consultation and practitioner-review workflow. | Django clinic models and views for profiles and consultation records. |
| **SmallBizCo Web** | Community website | A public-facing web experience and demo screens for a local-business directory and community product. | Next.js page and layout components. This entry covers the web experience. |

### Tools, agents, and web projects

| Project | Type | What it does | Implementation |
| --- | --- | --- | --- |
| **AI Visibility Audit** | Search intelligence tool | Combines site checks and an AI recall probe to produce a scorecard. | Next.js audit and comparison routes backed by a shared scoring engine. |
| **Sloan Recruit** | AI agent + web app | Ranks jobs for fit and drafts tailored application material for human review. | Python ranking and drafting engine, served through frontend API routes. |
| **Business Brain** | Multi-agent prototype | Turns a campaign brief into research and draft outreach, with a human approval step. | Separate research and drafting endpoints plus an agent workspace UI. |
| **Restaurant AI Front Desk** | Agent demo | A scenario-driven example of how an AI front desk could handle restaurant calls. | Next.js scenario selector and a simulated phone conversation interface. |
| **ServiceAi Sites Builder** | Website builder prototype | An editor and preview workflow for assembling and checking websites. | A browser prototype and separate preview-plan and audit routes. |
| **ServiceAi Signature Generator** | Web tool | Creates email signatures with a live preview and export workflow. | Next.js builder and server-side checkout and session handling. |
| **Vidcraft** | Video production tool | Models shot technique, pacing, and transitions so new footage can follow a reference’s structure. | Python schemas for framing, camera movement, transitions, sound, and pacing. |
| **Flipur Vision** | Interactive property demo | An interactive property presentation with before-and-after visual concepts. | Next.js experience with a separate image-editing route and paired media views. |

### iOS, watchOS, and macOS apps

| Project | Type | What it does | Implementation |
| --- | --- | --- | --- |
| **ServiceAi Tap** | iOS app + NFC | Pairs an NFC card with an editable digital profile and app-based onboarding. | SwiftUI app plus service-side NFC routing and profile rendering. |
| **DualCam** | iOS app | Captures front and rear iPhone camera views for an OBS workflow, with a prompter and camera controls. | Native iOS camera interface with separate streaming and session components. |
| **Kapture** | iOS app | Organizes screenshots with on-device classification and searchable text. | SwiftUI library and search views connected to an on-device classification service. |
| **Team Recorder** | iOS + watchOS app | A watch-first recording workflow with capture, transcript review, and an iPhone companion. | Native Watch and iPhone targets with segmented audio capture and a processing coordinator. |
| **Penfire** | macOS app | A local dictation tool with vocabulary and transcription settings. | ServiceAi’s adaptation of Handy, with a Rust/Tauri transcription core. |
| **Body Ops** | iOS + backend | A native workout planner with scheduling, session tracking, and workout swaps. | SwiftUI client and Python endpoints for reading, swapping, skipping, and rescheduling workouts. |
| **Sidescreen** | iOS + macOS app | Uses an iPhone as an extra display or a client for a Mac. | A native iOS app, a Mac capture helper, and shared connection code. |
| **Cadence Reply** | iOS app | Drafts replies in a messaging workflow, with the user in control of sending. | Native keyboard, share extension, and app components. |

