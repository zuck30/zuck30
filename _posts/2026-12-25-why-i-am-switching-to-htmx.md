---
layout: post
title: "why i am switching to htmx"
subtitle: "putting react down for a while"
date: 2026-12-25
permalink: /blog/why-i-am-switching-to-htmx/
read_time: "5 min read"
link_text: "read why i am switching to htmx"
---

i have been building with react for years. it is the first thing i reach for when a project needs a screen. but lately i ask myself the same question before i start something new: do i actually need react for this?

most of the time the answer is no.

<p align="center">
  <img src="{{ '/assets/blog/why-i-am-switching-to-htmx/cover.jpg' | relative_url }}" alt="from a heavy react box to a small htmx box sending html" width="800">
</p>

## the fatigue

the apps i build are mostly forms, lists, tables, dashboards. a cv builder. a portfolio. a small tool for a business. you log in, you see your data, you change it, you save it. the database is the source of truth already.

react asks me to copy that truth into the browser and keep two copies in sync. then i need fetching, caching, loading states, error states, and a state library for the state library. a simple form turns into three files and a hook.

and the setup keeps growing. a bundler, a router, a meta framework, a ui library, config files, lockfiles, a node_modules folder heavier than the project. every few months half of it changes. i have spent evenings on stale closures and effects that run twice. that is not building the product. that is fighting the tool.

the funny part is where the ecosystem is going now. server components. streaming html from the server. frameworks moving logic back to the server. it feels like everyone is slowly agreeing that rendering on the server was a good idea all along. htmx just starts there.

## what htmx is

htmx is one script tag. about 14kb, gzipped. you put attributes on your html and the browser can make requests and swap parts of the page without a full reload.

instead of the server sending json and the browser building the page from it, the server sends html. the browser puts that html where you tell it to. the idea is called hypermedia, and it is older than react. htmx just makes it work with the modern browser features we already have.

<p align="center">
  <img src="{{ '/assets/blog/why-i-am-switching-to-htmx/react-vs-htmx.png' | relative_url }}" alt="react sends json to a heavy client bundle, htmx sends html fragments straight into the page" width="800">
  <br>
  <sub>react sends json and lets the browser build the page. htmx sends html and swaps it in.</sub>
</p>

here is a button: `<button hx-post="/like" hx-target="#likes" hx-swap="outerHTML">like</button>`. next to it sits `<span id="likes">41</span>`.

you click it. htmx sends a post to `/like`. the server returns a new piece of html, like `<span id="likes">42</span>`. htmx puts it where the old one was. no json. no client state. no hydration. no build step.

## the loop

a request goes out, html comes back, part of the page is replaced. that is the whole loop. the server stays in charge. templates stay on the server, in whatever language i am already using there: django, flask, go templates, plain php. `hx-boost` can turn normal links and forms into ajax requests so navigation feels quick without turning the site into a single page app. `hx-push-url` keeps the address bar honest.

<p align="center">
  <img src="{{ '/assets/blog/why-i-am-switching-to-htmx/hypermedia-loop.png' | relative_url }}" alt="clicking a button sends an htmx request to the server and swaps the returned html fragment back into the page" width="800">
  <br>
  <sub>the hypermedia loop: click, request, html fragment back, swap.</sub>
</p>

the first time i used it i kept waiting for the other half. where is the router? where is the store? where is the build? there isn't one. it felt too simple. then i shipped a working form in one evening and stopped asking.

## the weight

i work alone. i bootstrap everything. a smaller stack means i can spend my time on the product instead of maintaining the setup. one server, templates, one script tag. that is a stack i can hold in my head.

it also matters for the people using what i build. here people browse on phones and buy data in small bundles. shipping a big javascript bundle, then a json response, then making the phone render the page costs more than sending one small html fragment. every kilobyte is money for someone.

<p align="center">
  <img src="{{ '/assets/blog/why-i-am-switching-to-htmx/the-weight.png' | relative_url }}" alt="a balance scale piled with npm, build, router, state and effects on one side, and tiny htmx on the other" width="700">
  <br>
  <sub>what a typical react setup was asking me to carry, next to htmx.</sub>
</p>

## where react still wins

i am not deleting react or saying it is dead. there are things i would still pick it for. a heavy client-side editor. a canvas app. offline-first. complex drag and drop. a real-time interface where a lot of state lives only in the browser. if the same logic has to run on web and mobile, react native still makes sense.

htmx is not "no javascript". you still write javascript when you need it. it just stops being the default for everything. and htmx expects a server that returns html. if you already have a json api serving a mobile app, htmx will not magically fix that. you add html endpoints or you keep another tool for that surface.

the complexity does not disappear either. you still have to think about where state lives, what each fragment owns, and how urls map to screens. the difference is where the work goes back to: the server, where i already have a database and templates and tests.

## why it matters to me

i wrote about the elm architecture a couple of weeks ago. what i liked there was that the view is a function of state, and the whole loop fits in your head. htmx feels like a cousin of that idea. the server holds the state, sends html, and the loop is just requests and swaps.

react is a great tool. it solved problems i do not have most of the time. right now i am building simple products for people who need them to load fast and work on cheap phones. htmx fits that better. so i am putting react down for a while and shipping with html.

the docs are short: https://htmx.org/docs/. the essays are at https://htmx.org/essays/ and the free book is at https://hypermedia.systems/. i read the docs in an evening. try one small page with it. if you have moved a real app to htmx, tell me what broke.
