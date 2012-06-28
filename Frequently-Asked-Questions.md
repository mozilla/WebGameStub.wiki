1. Why does "volo add someLibrary/iWantToUse" install the entire library source code, rather than just the consumable pieces?

    Browser-based libraries come in a variety of shapes and sizes, and 'volo add' often isn't able to guess exactly how they're intended to be consumed.  Fortunately, it's usually easy to create a packages.json file that tells volo this info so that other users don't run into the same road bump you did. More detailed information about libraries useful to gamers is [here](https://github.com/Mozilla/WebGameStub/wiki/game-library-volo-compatibility).

1. How is WebGameStub related to the [Minimalist HTML5 Game Template](https://blog.mozilla.org/labs/2012/05/introducing-a-minimalist-html5-game-template/) that you released previously?

    That effort has been superceded by combination of WebGameStub, which is much more tightly focused on a 2D canvas game, and the [minimal-app-template](https://github.com/mozilla/minimal-app-template/), which is really intended as more a "base class" upon which other templates (including WebGameStub!) are based.  Much of the work that went into the older release is still part of the WebGameStub and minimal-app-template.