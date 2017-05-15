_This document is a work in progress._

Here is the list of the most significant commits since the refactoring started (Feb 2017).
Less important commits are not shown here, please refer to the [full commit history](https://github.com/ShinDarth/Othello/commits/master) for more details.

### Bootstrap from the old project

- [Updated AngularJS version from 1.3.8 to 1.6.x](https://github.com/ShinDarth/Othello/commit/55dd97c50387c24bb2de21c1c85f6ead51546439)
- [Use npm to handle packages](https://github.com/ShinDarth/Othello/commit/cd591a259b9bc3a7b6d77e8362c19b534c31a70e)

### Break the application into AngularJS Components

Official doc: https://docs.angularjs.org/guide/component

From [Upgrading from AngularJS to Angular tutorial](https://angular.io/docs/ts/latest/guide/upgrade.html#!#using-component-directives):
> In Angular (2+), components are the main primitive from which user interfaces are built. We define the different parts of our UIs as components, and then compose the UI by using components in our templates. You can also do this in AngularJS, using component directives. These are directives that define their own templates, controllers, and input/output bindings - the same things that Angular components define. Applications built with component directives are much easier to migrate to Angular than applications built with lower-level features like ng-controller, ng-include, and scope inheritance.

- [Wrap the Othello into one root Component](https://github.com/ShinDarth/Othello/commit/ed5bd683063519a267f00a9c1b2608ab4383b20a)
- [Move start/restart button code into its own component](https://github.com/ShinDarth/Othello/commit/5ac200f7313ea1368bfd88eece65354cdef937f4)
- [Move board in its own component](https://github.com/ShinDarth/Othello/commit/337a643d3d0fe5f2fe40d8594e88915e4af121c8)
- [Move player score indicators in its own component](https://github.com/ShinDarth/Othello/commit/aec9c6b1e842df91b1014707c394bf83cbf5e80a)

### Move some logic into AngularJS services

https://docs.angularjs.org/guide/services

> AngularJS services are substitutable objects that are wired together using dependency injection (DI). You can use services to organize and share code across your app.

- [Wrap several functions into Services](https://github.com/ShinDarth/Othello/commit/cdbe90081f4b462f70b2d61ad887c0e23cfa62bf)

### Use ES6 modules and WebPack

- [Use webpack to handle es6 modules](https://github.com/ShinDarth/Othello/commit/2236a551dd179dbe6c276e32b9a6a1bf46de802d)

### TypeScript

https://www.typescriptlang.org/

- [Configure the TypeScript compiler with WebPack](https://github.com/ShinDarth/Othello/commit/9d893faa9ece214eb4ea9c514b8bc52bec2ae913)
- [Add DefinitelyTyped AngularJS definitions](https://github.com/ShinDarth/Othello/commit/2fc794f5bbb60af373ab35d052ed82b463a3076e) (see http://definitelytyped.org)
- [Use angular-ts-decorators to make the code style similar to Angular 2+](https://github.com/ShinDarth/Othello/commit/e6b7963828d2a624937c0b0055c0dc95c4fad07e) (see https://www.npmjs.com/package/angular-ts-decorators)
- [Rename files using the new Angular 2+ conventions](https://github.com/ShinDarth/Othello/commit/6f73d4cb5a26cef6ff0808c613567e4f0b2a7a4d)
[hr]

### Conclusion & Migration to Angular 4

With all those refactoring steps, my AngularJS application literally looked like an Angular 2+ app.

Proof of that and most important thing: it was very easy to actually migrate it to the newest Angular version (currently Angular 4), something that I did inside a new, separate repository called [ng-Othello](https://github.com/ShinDarth/ng-Othello).

What I did to actually migrate it to the new Angular framework was simply:

- Creating a new empty Angular 4 application using [Angular CLI](https://github.com/angular/angular-cli)

- Copy the AngularJS 1.x source code. Well, you can see the commit [here](https://github.com/ShinDarth/ng-Othello/commit/1111228a1f862cd0b34ac3147154f2ffcd45a651) but there is actually nothing to see. I literally copied and paste it so far. No edits here, **at this step the app is not working yet**.

- Then finally... I [**adapted the sources to make it work with the new Angular framework**](https://github.com/ShinDarth/ng-Othello/commit/2826041135b555733debd03c671dbc3303fcdaa1). 

Yes, that one is the real commit diff of the transition from AngularJS 1.x and Angular 2+. Mostly it's just renaming of system directories (like ``ng-class`` to ``[ngClass]`` and stuff like that), changing the decorator imports (replacing the ``angular-ts-decorators`` with the ``@angular/core``) and a bunch of other little stuff.
