---
title: BulletVerse
description: A one-finger roguelike shooter. You are a turret descending into an abandoned bunker, holding the lift door against zombies.
layout: bulletverse-landing
landing: true
landing_css: css/bulletverse-landing.css
# Hidden until the soft launch: the link goes only into the Fellowship application.
noindex: true
sitemap:
  disable: true
outputs: [html]

tagline: Hold the door. Go deeper.
kind: Game
pitch: "You are a turret descending into an abandoned bunker of unknown depth, floor by floor. The lift door behind you is your health bar. Swipe to aim; the gun fires automatically while the crosshair is on target."
status: "In development · Soft launch on Google Play in April 2027 · App Store later"

# A link of # (or empty) shows the store badge or the button without a link until the real one exists.
playLink: "#"
appStoreLink: "#"
videoLink: "https://www.youtube.com/watch?v=4Ny07fWl6n8"
videoLabel: Watch gameplay
studio: Lootonomics
email: ""

hero_screens:
  - {img: /bulletverse/shot-1.jpg, alt: "The turret firing at a zombie crowd"}
  - {img: /bulletverse/shot-2.jpg, alt: "Picking one of three cards after a stop"}
  - {img: /bulletverse/shot-3.jpg, alt: "A shotgun blast into a group of zombies"}

features_title: "How it plays"
features:
  - title: You're the turret
    text: "Four guns, each with its own rhythm. Stack cards for a strong build and add frost, fire, lightning or poison to your bullets."
  - title: Know your zombies
    text: "Skin shows whether a zombie is fast, basic or heavy. Clothes tell you who they were: scientists, helmeted soldiers or armored special forces with shields."
  - title: Aim across floors
    text: "You see several floors at once. Swipe to aim at any zombie as they take different routes down to your lift door."
  - title: Depth is your score
    text: "Stops last 1 to 3 minutes, with a boss every ten stops. Pick one of three cards after each stop."

stack:
  - {name: "Unity 6.3 LTS", text: "Engine for the whole game."}
  - {name: "URP (Forward+)", text: "Universal Render Pipeline for the mobile look."}
  - {name: "Addressables + Zenject", text: "Asset loading per level, and dependency injection for the game's services."}
---
