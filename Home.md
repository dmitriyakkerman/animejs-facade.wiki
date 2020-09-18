# AnimeJS-Facade

Download:

1. Download Anime.js via npm or manual download:

Npm

npm install animejs --save
Manual download

Anime.js

2. Download AnimeFacade

Usage:

ES6 import:

import anime from 'animejs/lib/anime.es.js';
import AnimeFacade from 'animejs-facade.min.js'
Require:

const anime = require('animejs');
const animeFacade = require('animejs-facade.min.js');
Script:

<script src="anime.min.js"></script>
<script src="./dist/js/animejs-facade.min.js"></script>
Markup:

Preset with default options:

new AnimeFacade('.logo', {
    preset: {
        name: 'scaleIn'
    }
});    
Preset with custom options:

new AnimeFacade('.logo', {
    preset: {
        name: 'scaleIn',
        params: {
            scale: [0, 1],
            duration: 2500,
            easing: "easeOutBounce",
            offset: -500
        }
    },
    direction: 'alternate'
});  

***
