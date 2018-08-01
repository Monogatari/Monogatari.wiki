# Monogatari Design Goals

There are a lot of visual novel engines out there, each one of them has been implemented with a very specific goal in mind and Monogatari is not the exception. 

Monogatari is out there to provide a **modern web experience** for visual novels. To bring the best experience, it differences itself from other Web engines that focus on providing the functionality through the HTML5 Canvas element, while Canvas is awesome, it also lacks simplicity and makes it harder for people to simply write their novel, to break free from the chains of complicated programming.

> Every Monogatari Visual Novel is actually a Website that just happens to be a game.

Monogatari is thought not as a game engine but as a web development framework. Every Monogatari visual novel is a website that just happens to be a game, not the other way around and this is why it uses HTML, JS and CSS the same way you would use them for a simple website. When someone plays a game in Monogatari, it feels familiar, it feels like it fits the modern web perfectly.

## Code anywhere, Play anywhere

Since a visual novel made in Monogatari is a simple website, it should be possible to just open the files and start developing a game, no need to install anything or have any special setup.

There are a lot of things in Node and NPM that Monogatari could take advantage of but that would also require game developers to setup node first before starting working on their novel. This is the opposite of what Monogatari aims to achieve, you should be able to work on your game on any platform, with any tools and without having to install a single thing. Of course, this also applies to your players! They should be able to just play.

To keep this promise, Monogatari is now distributed as a library meaning core developers can take advantage of Node and NPM packages while game developers can keep working without it.

## It is all about sharing

Monogatari is made with sharing in mind, it is not trying to compete with other engines and it never will. Its goal is to make sure Visual Novels can reach more and more people, the more engines and options available to game developers the better! There is no silver bullet here, every engine has a unique set of features and developers should choose the one that fits their needs the best!