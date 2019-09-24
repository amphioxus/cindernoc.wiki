# Cinder Nature of Code Examples 

**Note:** I'm in the process of copying my code from BitBucket to Github, after the former stopped support for Mercurial. Here's the original wiki: [https://bitbucket.org/amphioxus/cindernoc/wiki/Home](https://bitbucket.org/amphioxus/cindernoc/wiki/Home)


This project is my attempt at learning C++ by translating the [Processing](http://processing.org) / Java examples of Daniel Shiffman's book "[The Nature of Code](http://natureofcode.com)", using XCode 5 on Mac OS 10.8. I'm using [Cinder](http://libcinder.org) version 0.8.5.

This wiki serves as my notebook to keep track of my progress, to jot down things I learned along the way, and to function as an overview of all the projects. The source code for each project can be found in the [source tab](https://bitbucket.org/amphioxus/cindernoc/src) by drilling down to the project's corresponding directory. 

* [[Chapter 1|NOC Chapter 1]] - Vectors
* [Chapter 2](NOC Chapter 2) - Forces
* [Chapter 3](NOC Chapter 3) - Oscillations
* [Chapter 4](NOC Chapter 4) - Particle Systems
* [Chapter 5](NOC Chapter 5) - Physics Libraries (Box2D examples)
* [Chapter 6](NOC Chapter 6) - Autonomous Agents
* [Chapter 7](NOC Chapter 7) - Cellular Automata (CA)
* [Chapter 8](NOC Chapter 8) - Fractals
* [Chapter 9](NOC Chapter 9) - The Evolution of Code (Genetic Algorithms)
* [Chapter 10](NOC Chapter 10) - Neural Networks


_Note:_ There already is a project doing the same thing available on GitHub. It's by Nathaniel Koch, and can be found at (https://github.com/nathankoch/nature-of-code-cinder). I have looked at his excellent example code a few times when I got stuck early on, but for the most part I'm trying not to peek before I can implement my own example programs. (His project is certainly more reliable, since he knows what he's doing, while I'm just learning C++)

Addendum: Here's another set of translated NOC examples: 

https://github.com/gregkepler/The-Nature-of-Code-Examples

##Contact

Leave a comment here if you have any questions:

http://www.amphioxus.org/content/nature-code-cinder-framework


=================================================


## Wiki how-to

Wiki repository URL for cloning / pushing / pulling:

```
https://amphioxus@bitbucket.org/amphioxus/cindernoc/wiki
```

### Syntax notes:

[Markdown](http://daringfireball.net/projects/markdown/) syntax.


Syntax highlighting through the [Pygments][] library).

[Pygments]: http://www.pygments.org/


Here's an example of some Python code:

```
#!python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```