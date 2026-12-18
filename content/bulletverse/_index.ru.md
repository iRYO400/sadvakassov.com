---
title: BulletVerse
description: "Шутер-рогалик с управлением одним пальцем. Вы играете за турель, спускаетесь в заброшенный бункер и защищаете дверь лифта от зомби."
layout: bulletverse-landing
landing: true
landing_css: css/bulletverse-landing.css
# Hidden until the soft launch: the link goes only into the Fellowship application.
noindex: true
sitemap:
  disable: true
outputs: [html]

tagline: "Держите дверь. Спускайтесь глубже."
kind: Игра
pitch: "Вы играете за турель и этаж за этажом спускаетесь в заброшенный бункер неизвестной глубины. Дверь лифта за вашей спиной — ваша шкала здоровья. Ведите пальцем по экрану, чтобы целиться. Пока перекрестие на цели, оружие стреляет автоматически."
status: "В разработке · Сборка для Android · Пробный запуск в Google Play в апреле 2027 года"

testLink: "#"
testLabel: "Google Play · Апрель 2027"
videoLink: "#"
videoLabel: Смотреть геймплей
studio: Lootonomics
email: ""

hero_screens:
  - {img: /bulletverse/shot-1.jpg, alt: "Турель стреляет по толпе зомби"}
  - {img: /bulletverse/shot-2.jpg, alt: "Выбор одной из трёх карт после остановки"}
  - {img: /bulletverse/shot-3.jpg, alt: "Выстрел из дробовика по группе зомби"}

features_title: "Как устроена игра"
features:
  - title: Tower defense из кресла турели
    text: "Вы не строите оборону — вы и есть оборона."
  - title: Зомби легко различить с первого взгляда
    text: "По коже видно, какой перед вами зомби — быстрый, обычный или тяжёлый. По одежде видно, кем они были при жизни — учёными, солдатами в касках или бойцами спецназа в броне и со щитами."
  - title: Бункер в разрезе
    text: "Зомби перемещаются между этажами разными путями, и вы видите, откуда идёт толпа."
  - title: Короткие остановки, долгие забеги
    text: "Остановка длится от 1 до 3 минут, затем вы выбираете 1 из 3 карт. Десять остановок составляют главу с боссом. Глубина — ваш счёт, а рекорд глубины с одним оружием открывает следующее."

stack:
  - {name: "Unity 6.3 LTS", text: "Engine for the whole game."}
  - {name: "URP (Forward+)", text: "Universal Render Pipeline for the mobile look."}
  - {name: "Addressables + Zenject", text: "Asset loading per level, and dependency injection for the game's services."}
---
