# Hi, I'm Terje 👋

![Me on Galten at sunset, looking across the fjord towards Sortland](images/banner.jpg)

Welcome, and thanks for stopping by!

I'm a software developer in Vestfold, Norway. I build websites, apps and tools that make everyday tasks easier, mostly with **Laravel, Vue, TypeScript and Python**. I also love photography and electronics, so many of my projects end up with a camera and a Raspberry Pi in them.

**I'm open to new projects and job opportunities.** [Send me an email](mailto:terje@nesthus.no), in Norwegian or English.

## 🥾 [TurLink](https://github.com/ekstremedia/turlink)

A hiking map for Norway that runs in your browser, at **[turlink.no](https://turlink.no)**. Find marked trails, record your walk, and share it with friends, live or afterwards. Walks are private until you share them, and you don't need an account to get started.

It also has a [GPX tool](https://turlink.no/gpx) that shows your track on a map and in 3D, fixes GPS errors and draws new routes. Files open on your own device and are only uploaded if you save them to your account.

It's built with Rust, Vue and PostGIS, and the same Rust code that runs on the server also runs in the browser as WebAssembly. The website and API are open source under the MIT licence, so you can read the code, run your own copy or contribute. Android and iPhone apps are in testing, and their code is private.

The 3D maps come from **[kart3d](https://github.com/ekstremedia/kart3d)**, my open source toolkit built on MapLibre. It puts a route on real terrain with Norwegian maps, and flies a camera along it. It works on its own or as a Vue component, and it's [on npm](https://www.npmjs.com/package/kart3d).

## 📰 [Vestfold.info](https://vestfold.info)

Everything local in Vestfold, gathered in one place and updated all day. It sums up the day's news with links to the local papers, and lists job openings from NAV, concerts and shows, places to eat with opening hours, and the weather hour by hour.

Pages you have open tell you when something new comes in. You can also install it as an app, and it works offline with the last content it fetched. It's built with Laravel, Nuxt and PostgreSQL, and comes in Bokmål, Nynorsk, English and Spanish.

## 📷 [raspilapse](https://github.com/ekstremedia/raspilapse)

My magnum opus. Raspilapse turns a Raspberry Pi and a camera module into a timelapse camera that runs around the clock, all year.

The hard part is the change from day to night. Raspilapse adjusts the exposure little by little, from a fraction of a millisecond in daylight to 20 seconds in the dark, so a sunset fades into a night sky without flicker or sudden jumps. By day it can blend several exposures into one picture, which keeps the detail in both the bright sky and the dark ground. Every morning it turns the day before into a finished video.

It's written in Python, and it runs the cameras on my own website.

▶️ **[Watch a sunset turn into night](https://youtu.be/AAI5toBP7wc?t=75)** · 🔴 **[See the cameras live](https://nesthus.no/public/cameras)**

## 📦 Laravel packages

- **[laravel-netatmo-weather](https://github.com/ekstremedia/laravel-netatmo-weather)**: collects data from your Netatmo weather stations, with ready-made pages you can share publicly
- **[laravel-yr](https://github.com/ekstremedia/laravel-yr)**: weather forecasts, sunrise, sunset and moon phases from Yr and MET Norway
- **[laravel-youtube](https://github.com/ekstremedia/laravel-youtube)**: uploads and manages YouTube videos, and fetches transcripts

## 🦍 [Ape](https://github.com/ekstremedia/ape)

Short for Agent Plan and Execute. It helps AI coding agents like Claude Code and Codex with bigger jobs: write a plan first, then let smaller agents carry it out, with an independent review. The plan is a plain Markdown file that keeps your place, so you can stop and pick up again later.

## 🌌 [nesthus.no](https://nesthus.no)

My own website, with live cameras, weather, tides and northern lights, updated in real time.

I keep the code for Vestfold.info and nesthus.no private. I'm happy to show you around.

## Say hello

✉️ [terje@nesthus.no](mailto:terje@nesthus.no) · 🌍 [nesthus.no](https://nesthus.no) · 🎬 [Timelapses on YouTube](https://www.youtube.com/@TerjeNesthus)
