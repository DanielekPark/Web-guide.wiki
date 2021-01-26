USING SASS
WATCHING FOR CHANGES (COMMAND LINE complies sass files to the final css file)
sass --watch input.scss : output.scss		input.scss is the input file; output.scss output file 


***

RECOMMENDED ORGANIZE FILES INTO 2 SEPARATE DIRECTORIES ONE FOR WORKING SCSS & 
FINAL OUTPUT FILE
sass --watch scss:css		watches scss folder outputs to css folder
E.G.
CSS
   css/style.css
SCSS
    style.scss


***

SASS VARIABLES (like javascript variables)

====INPUT====

`$color-primary: #278da4;`
`.btn-info{`
  `background-color: $color-primary;`
`}`

====OUTPUT====

`.btn-info{`
`background-color: #278da4;`
`}`

***
NESTING RULES (TRY NOT TO NEST MORE THAN 2 LEVELS DEEP)

====INPUT====

`.main-nav{`
  `margin-top: 1em;`
  `li{`
    `display: inline-block; `
    `margin: 0 0.6em`
  `}`

  `a{`
    `color: white;`
    `font-size: 0.85em;`
    `text-decoration: none;`
    `text-transform: uppercase;`
    `padding: 0.5em`
  `}`
`}`

=====OUTPUT=====

`.main-nav{`
  `margin-top: 1em;`
`}`
`.main-nav li{`
    `display: inline-block; `
    `margin: 0 0.6em`
`}`
`.main-nav a{`
    `color: white;`
    `font-size: 0.85em;`
    `text-decoration: none;`
    `text-transform: uppercase;`
    `padding: 0.5em`
`}`

***

THE & REFERS TO THE PARENT

=====INTPUT=====

`a{`
  `color: $color-primary;`
  `&:hover{`
    `color: $color-secondary;`
  `}`
`}`

=====OUTPUT=====

`a{`
  `color: #278da4;`
`}`
`a:hover{`
  `color: $color-secondary;`
`}`

***

=====INPUT=====

`p{`
  `margin-bottom: 1.25em;`
  `.intro &{`
    `font-size: 1.2em;`
  `}`
`}`

=====OUTPUT=====

`p{`
  `margin-bottom: 1.25em;`
`}`

`.intro p{`
  `font-size: 1.2em;`
`}`

***
MIXINS(ARE LIKE REPEATED CSS RULES). MIXINS NEEDS TO BE DEFINED 1ST BEFORE BEING USED.
@include adds the styles to the rule
===INPUT===

`@mixin skewed {`
  `content : '';`
  `display: block;`
  `width: 100%;`
  `height: 50px;`
  `position: absolute;`
  `transform: skewY(-2deg); `
`}`

`footer {`
  `position: relative;`
  `&::before{`
    `@include skewed;`
    `background-color: $white;`
    `bottom: -25px;`
  `}`
`}`

===OUTPUT==
`footer{`
  `position: relative;}`
`footer::before{`
  `content : '';`
  `display: block;`
  `width: 100%;`
  `height: 50px;`
  `position: absolute;`
  `transform: skewY(-2deg);   `
`}`

***
===INPUT===
`@mixin skewed {`
  `&::after{`
    `content : '';`
    `display: block;`
    `width: 100%;`
    `height: 50px;`
    `position: absolute;`
    `transform: skewY(-2deg);     `
  `}`
`}`

`footer {`
  `position: relative;`
  `@include skewed `
`}`

===OUTPUT===
`footer::after{`
    `content : '';`
    `display: block;`
    `width: 100%;`
    `height: 50px;`
    `position: absolute;`
    `transform: skewY(-2deg);   `
`}`

***
@include allows you to dynamically add content wherever they're included; the @content needs to be in the css rule
===INPUT===
`@mixin skewed {`
  `&::after{`
    `content : '';`
    `display: block;`
    `width: 100%;`
    `height: 50px;`
    `position: absolute;`
    `transform: skewY(-2deg);`
    `@content`
  `}`
`}`

`header {`
  `p{`
    `color: $color-accent;`
    `font-size: 1.25em;`
    `margin: 0;`
  `}`
  `@include skewed {`
    `background-color: $white;`
    `bottom: -25px; `
  `}`
`}`

`footer{`
  `padding: 2em 0 0;`
  `height: 100px; `
  `background-color: $color-shade;`
  `margin-top: 3.5em;`
  `position: relative; `
  `@include skewed {`
    `background-color: $color-shade;`
    `top: -25px`
  `}`
`}`

===OUTPUT===
`footer{`
  `padding: 2em 0 0;`
  `height: 100px; `
  `background-color: $color-shade;`
  `margin-top: 3.5em;`
  `position: relative;`
`}`
`footer::after{`
    `content : '';`
    `display: block;`
    `width: 100%;`
    `height: 50px;`
    `position: absolute;`
    `transform: skewY(-2deg);`
    `background-color: #eee;`
    `top: -25px`
`}`

***
@extends shares the style of another selector
===INPUT===
`.btn{`
  `padding: 0.75em 1.5em;`
  `border-radius: 0.35em; `
`}`
`.btn-callout{`
  `@extend .btn`
  `font-size: 1.1em;`
  `background-color: $color-secondary; `
`}`
`.btn-info{`
  `@extend .btn;`
  `font-size: 0.85em;`
  `background-color: $color-primary;`
  `margin-top: auto; `
`}`

===OUTPUT===
`.btn, .btn-callout, .btn-info{`
  `padding: 0.75em 1.5em;`
  `border-radius: 0.35em; `
`}`
`.btn-callout{`
  `font-size: 1.1em;`
  `background-color: $color-secondary; `
`}`
`.btn-info{`
  `font-size: 0.85em;`
  `background-color: $color-primary;`
  `margin-top: auto; `
`}`


***
PARTIALS ALLOW YOU TO SPLIT YOUR STYLES IN SEPARATE FILES
LIKE PLACING ALL YOUR SASS VARIABLES IN ONE FILE; GROUPING RELATED STYLES INTO ANOTHER FILE (E.G. partials)
TO CREATE A PARTIAL USE _ IN FRONT THE FILE NAME E.G: 
_variables.scss
_mixins.scss

AT THE THE TOP OF THE PARTIAL FILE IMPORT THE FILE THAT ARE NEEDED 
(@import 'paritals/variables') WHEN IMPORTING A FILE YOU CAN LEAVE OUT THE _
IF THERE ARE MULTIPLE FILES IMPORTED YOU CAN IMPORT LIKE THIS: 
`@import 'paritals/variables',`
	`'partials/mixins',`
	`'partials/helpers'`

IMPORTING PARTIALS INTO ANOTHER PARTIAL
E.G: IMPORTING ALL PARTIALS INTO style.scss
`@import 'paritals/variables',`
	`'partials/mixins',`
	`'partials/helpers',`
	`'partials/main-styles'`

***
COLOR FUNCTIONS (CALCULATES THE NUMBER & GIVES IT A VALUE) 
===INPUT===
$base: #3acec2;
$base-dark: darken($base, 25%);
$base-light: lighten($base, 25%);
header{
  background-color: $base;
 p{
   color: $base-dark;
 }
}
.main-nav a{
  color: $base-light; 
}
===OUTPUT===
`header{`
  `background-color: #3acec2;`
`}`
`header p{`
  `color: #1b6d67;`
`}`
`.main-nav a{`
  `color: #a0n7e2; `
`}`
COMPLEMENTARY COLORS FOR COLOR FUNCTIONS (CREATES A VIBRANT COLOR CONTRAST)
`$complement: complement($base)`
`$complement-light: lighten($complement, 10%)`
`header{`
  `background-color: $base;`
  `h2{`
    `color: $complement`
  `}`
`}`
`.btn{`
  `color: $base; `
  `background-color: $complement`
    `&:hover{`
      `background-color: $complement-light; `
  `}`
`}`


***
SASS FUNCTIONS (SIMILIAR TO MIXINS; GOOD FOR REUSING FOR CALCULATIONS)
===INPUT===
`@function divide($a, $b){`
  `@return ($a / $b)`
`}`
`.test{`
  `line-height: divide(32px, 16px)`
`}`

===OUTPUT===
`.test{`
  `link-height: 2; `
`}`

====INPUT====
`@function px-to-pc($target, $context: $max-width){`
  `@return ($target /$context) * 100%`
`}`
`.text{`
  `width: px-to-pc(400px)`
`}`
===OUTPUT===
`.text{`
  `width: 40%`
`}`

***
USING NULL TO PREVENT UNNECESSARY CSS OUTPUT
===INPUT===
`@mixin roundy($dim, $border:null){`
  `width: $dim;`
  `height: $dim;`
  `border: $brdr; `
  `border-radius: 50%;`
`}`
`.img-featured{`
  `@include roundy(165px);`
  `margin-top: 75px;`
  `position: relative;`
  `z-index: 100;`
  `@media(max-width: $break-xs){`
    `display: none; `
  `}`
`}`
===OUTPUT===
`.img-featured{`
  `width: 165px;`
  `height: 165px;`
  `border: $brdr; `
  `border-radius: 50%;`
  `margin-top: 75px;`
  `position: relative;`
  `z-index: 100;}`
`@media(max-width: 575px){`
  `.img-featured{`
    `display: none;`
  `}`
`}`

***
CONDITIONALS OUTPUT BLOCKS OF STYLES UNDER CERTAIN CONDITIONS
`body{`
  `@if(1 > 100){`
    `background-color: green;`
  `}`
  
  `@if(1 + 1 == 2){`
    `background-color: red; `
  `}`
`}`
 /* BACKGROUND COLOR WILL BE RED */
/* 2ND CSS RULE WILL APPLY */

***
SASS MAPS 
INSIDE MAPS STORE DATA INSIDE KEY VALUE PAIRS LIKE OBJECTS
YOU CAN DEFINE KEYS WITHOUT THE QUOTES BUT ITS BEST PRACTICE TO DO SO
===INPUT===
`$breakpoints : (`
  `'xs': 575px,`
  `'sm': 576px,`
  `'med': 768px,`
  `'lg': 992px `
`)`

`@mixin mq($break){`
  `@if $break == 'xs'{`
    `@media(max-width: map-get($breakpoints, 'xs')){`
      `@content; `
    `}`
`}`
====OUTPUT====
`@media(max-width: 575px){`
  `header h1{`
    `font-size: 3.4em;`
  `}`
`} `

***
LOOPS
====INPUT====

`@for $i from 1 through 10{`
  `.box{`
    `background-color: tomato`
  `}`
`}`
====OUTPUTS==== `.box{background-color: tomato;}` 10 times

===INPUT===
`@for $i from 1 through 5{`
  `.box-#($i){`
    `background-color: tomato`
  `}`
`}`
===OUTPUTS===
`.box-1{background-color: tomato;}`
`.box-2{background-color: tomato;}`
`.box-3{background-color: tomato;}`
`.box-4{background-color: tomato;}`
`.box-5{background-color: tomato;}`

===INPUT===
`@for $i from 1 through 5{`
  `.box-#($i){`
    `background-color: adjust-hue(tomato, i * 20);`
  `}`
`}`
===OUTPUT===
adjust-hue  ADJUSTS COLOR DEPENDING ON THE 2ND ARGUMENT, REQUIRES 2 ARGUMENTS, THE COLOR & A NUMBER A DIFFERENT COLOR FOR EACH SELECTOR
`.box-1{background-color: #ffa047;}`
`.box-2{background-color: #ffde47;}`
`.box-3{background-color: #e3ff47;}`
`.box-4{background-color: #a6ff47;}`
`.box-5{background-color: #68ff47;}`
***

EACH LOOP; LIKE LOOPING THROUGH AN ARRAY
===INPUT===
`$people: ('andrew', 'alena', 'joel', 'daniel', 'nick', 'aisha');`
`@each $person in people{`
  `.list-#($person){`
    `background-image: url('img/#($person).jpg')`
  `}`
`}`
===OUTPUTS===
`.list-andrew{background-image: url("img/andrew.jpg")}`
`.list-alena{background-image: url("img/alena.jpg")}`
`.list-joel{background-image: url("img/joel.jpg")}`
`.list-daniel{background-image: url("img/daniel.jpg")}`
`.list-nick{background-image: url("img/nick.jpg")}`
`.list-aisha{background-image: url("img/aisha.jpg")}`

***
LOOPING THROUGH MAPS
(DIFFERENT CLASSES WITH COLORS EXAMPLE)
USING AN EACH LOOP IN A MAP
====INPUT===
`$themes:(`
  `"ent": #79ccf5, `
  `"arch": #fd6f6,`
  `"edu": #23bbae,`
  `"sim": #2377bb,`
  `"soc": #ada3fo`
  `"games": #3cb144`
`);`
`@each $theme, $color in $themes{`
  `icn-#{theme}`
    `color: $color;  `
  `} `
`}`
===OUTPUTS===
`.icn-ent{color: #79ccf5} `
`.icn-arch{color: #fd6f6} `
`.icn-edu{color: #23bbae} `
`.icn-sim{color: #2377bb} `
`.icn-soc{color: #ada3fo} `
`.icn-games{color: #3cb144} `

***

SOURCE MAP HELPS WITH FINDING THE SOURCE CODE IN THE DEVELOPER TOOLS CLICK ON SETTINGSUNDER SOURCES CHECK ENABLE CSS SOURCE MAP
