Right now, there is a small (but growing) number of libraries useful to games that install out-of-the-box using volo.  Here's a list of some current known ones and their state.  

You may run into a library where 'volo add' installs the entire source tree, rather than just the consumable bits.  If it's not already listed here, please file [an issue](https://github.com/gladiusjs/html5-game-template/issues).  

If you're a bit more adventurous and comfortable with package.json files, [please help teach volo about unusual browser libraries](https://github.com/volojs/repos/wiki/teach-volo-about-unusual-browser-libraries).

If you're a library maintainer and you'd like your library to work with volo out of the box, see the [browser library best practices](https://github.com/volojs/volo/wiki/Library-best-practices) documentation.

## Just Works

* [buzz](http://buzz.jaysalvat.com/) (audio element library)
* [cannon.js](https://github.com/schteppe/cannon.js) (lightweight 3D physics engine)
* [crafty.js](http://craftyjs.com/) (entity-component game engine)
* [CubicVR.js](http://cubicvr.org/) (3D engine; volo currently pulls from master branch)
* [gl-matrix](https://github.com/toji/gl-matrix) (Matrix and Vector library for High Performance WebGL apps)
* [gladius-core](https://github.com/gladiusjs/gladius-core/) (entity-component game engine)
* [input.js](https://github.com/jbuck/input.js/) (GamePAD API high-level helper)
* [JigLibJS](https://github.com/supereggbert/JigLibJS) (JigLib 3D physics engine port)
* [jQuery](http://jquery.com/)
* [kripken/ammo.js](https://github.com/kripken/ammo.js/) (Bullet 3D physics engine cross-compiled)
* [kripken/box2d.js](https://github.com/kripken/box2d.js/) (Box2D physics engine cross-compiled)
* [Physijs](https://github.com/chandlerprall/Physijs) (Physics plugin for Three.js)
* [Sprite.js](https://github.com/batiste/sprite.js/) (Efficient cross-browser sprite animation)
* [stats.js](https://github.com/mrdoob/stats.js/) (Frame rendering perf monitor widget)
* [Three.js](https://github.com/mrdoob/three.js/) (3D engine)
* [tQuery](http://jeromeetienne.github.com/tquery/) (jQuery-style extension system for Three.js; this build uses the -all version and includes Three.js)

## needs package.json override
* jukebox (audio version without flash)
* [SoundManager2](http://www.schillmania.com/projects/soundmanager2/) (audio helper library; this version has no flash fallback)
* audiolib.js (package.json main entry points into space)
* Audiolet
* [viewporter](https://github.com/zynga/viewporter) (lib to simplify mobile meta viewport tag handling)

## needs [improved tag heuristic in volo](https://github.com/volojs/volo/issues/50)
* TweenJS (pulls the wrong version despite tag)
* EaselJS (pulls the wrong version despite tag)

## needs tweak
* [PreloadJS](http://www.createjs.com/#!/PreloadJS) (asset loader) (see https://github.com/volojs/volo/issues/44 for details) 

## needs package.json & library maintainer needs to tag (or update tag)
* GLGE
* SoundJS

## maintainer needs to tag
* [KineticJS](http://kineticjs.com/) (2D Canvas library that supports interactivity)

## needs built version and package.json
* gladius math
* sink.js (low-level audio library)
* jukebox with Flash fallback
* SoundManager2 with Flash fallback
* Akihabara
* pl (includes box2dWeb used by Ted's tank game)
* [JigLibJS2](http://brokstuk.com/jiglibjs2/) (3D Physics Engine)
* [machine.js](http://machinejs.maryrosecook.com/) (behavior trees)

## to test
* socket.io or socket.io-client?
* wd? (something rob hawkes mentioned that is a competitor to socket.io)
* XAudioJS
* dynamicaudio.js
* other things from <https://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-browser-Polyfills>
* sencha touch
* jsGameSoup
* Sprite3D.js
* jsfx