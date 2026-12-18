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
status: "In development · Android build · Soft launch on Google Play in April 2027"

# A link of # (or empty) shows a disabled button until the real link exists.
testLink: "#"
testLabel: "Google Play · April 2027"
videoLink: "#"
videoLabel: Watch gameplay
studio: Lootonomics
email: ""

hero_screens:
  - {img: /bulletverse/shot-1.jpg, alt: "The turret firing at a zombie crowd"}
  - {img: /bulletverse/shot-2.jpg, alt: "Picking one of three cards after a stop"}
  - {img: /bulletverse/shot-3.jpg, alt: "A shotgun blast into a group of zombies"}

features_title: "How it plays"
features:
  - title: Tower defense from the turret's seat
    text: "You don't build the defense, you are the defense."
  - title: Zombies read at a glance
    text: "Skin shows the build: fast, basic or heavy. Clothes show who they were: scientists, soldiers in helmets, armored special forces with shields."
  - title: A cutaway view of the bunker
    text: "Zombies take different routes between floors, so you can see where the crowd is coming from."
  - title: Short stops, long runs
    text: "A stop takes 1 to 3 minutes, then you pick 1 of 3 cards. Ten stops make a chapter with a boss. Depth is your score, and your best depth with a gun unlocks the next one."

stack:
  - {name: "Unity 6.3 LTS", text: "Engine for the whole game."}
  - {name: "URP (Forward+)", text: "Universal Render Pipeline for the mobile look."}
  - {name: "Addressables + Zenject", text: "Asset loading per level, and dependency injection for the game's services."}
---
