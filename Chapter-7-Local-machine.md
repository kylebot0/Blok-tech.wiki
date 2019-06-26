# Preferences
## Local machine
I customized the local machine to my liking. I like a consise, simple and straight-forward terminal that just says where i am and if i have new mail. My bash profile just exports two things, my name and where i'm at.
```
export PS1="___________________    | \w @ "Kyle" (\u) \n| => "
export PS2="| => "
```

![](https://github.com/kylebot0/Blok-tech/blob/development/Images/localmachine.png)

## Github workflow
For pushing commits i'm using the git cli, this is because it works great with VSCode. You can see whenever you changed something and if you created something. It's also a lot faster (in my opinion) than the desktop client in adding and committing. I only use the github desktop client when i need to check if everything pushed correctly to the branches, or when i'm making pull requests. Switching branches and pushing to branches is also done in VSCode. 

## Editor
The editor i'm currently using is Visual Studio Code. It's styling template is Monokai, i'm using this styling because it's easy to recognize certain functions, scopes and variables because of the colors, besides that it's easy for the eyes and can be used all day without getting a headache (i've been there). Before i used VSCode, i used Atom. The reason i switched is because VSCode is just more powerful in executing commands and quick switching between projects.

* Atom is a platform build on Electron, it is fast compared to other editors (Sublime and Brackets). While using this editor i found that it has a couple of bugs which quite frankly annoyed me. However the plugin support is great and the customization options are also fantastic.

* Visual Studio Code is made by Microsoft and widely used by Front-end developers, instead of his big brother, Visual Studio, which is used by many back-end developers. VSCode is much faster and simpler to use compared to VS, therefore better for front-end developing. Compared to Atom it is in my opinion much more powerful, with a built in terminal, gitlens and more plugin support. It can be customized pretty good, but Atom has the edge on that one.

***

![](https://github.com/kylebot0/Blok-tech/blob/development/Images/editor1.png)
![](https://github.com/kylebot0/Blok-tech/blob/development/Images/editor2.png)

***

Next to that i got icons for certain map names and file names, it's easier to recognize in what map you're working in and in what kind of file.

***

![](https://github.com/kylebot0/Blok-tech/blob/development/Images/editor3.png)

## Templating
The current templating engine i'm using is pug, the reason i chose this is because i'm already familiar with it, the docs are great and you can write enormous amounts of code in just a matter of time. I've also researched other templating engines to look at what might be better to use in a project. Normally i would choose some other thing to try out and gain more knowledge in the area of templating engines. But because i switched many other things around in this project, i thought it would be smart to also just stay familiar with one thing.

* EJS Simple templating engine which uses plain Javascript. It's a user friendly engine and has a small learning curve, if you know normal html you know EJS. Error handling is also great, with consise messages.
* Handlebars is interesting as it uses normal html, but with a twist. You can actually deliver templates in a script tag, therefore it works great with vanilla JS. It has a small learning curve, therefore easy to learn.
* Pug is the one i chose, because you can write enormous amounts of code in a fraction of time. It does have somewhat of a learning curve and error handling is not too great. Every indentation can cause an error, or cause an element to be stuck in another element. The docs for pug make up for the fact that it has a learning curve. 

## Javascript type
I'm used to writing Javascript code in the ECMAScript 5 standard, most of the things i learned from Javascript were also in that type. For this project i decided to switch things around and try the ECMAScript 6 variant. I started looking at what kind of new features it had to offer and it looked great! So i gave it a chance in the JS bootcamp and decided that is was a good decision and it stuck around. The arrow functions were much more consise and it fit perfectly with the template engine, which was also consise.

## Eslint
I've chosen for Eslint instead of it's competitor Jshint, because it has a way better support for ES6, which i'm currently using. 
(see: https://www.slant.co/versus/8627/8628/~jshint_vs_eslint) It also gives clear warnings, so i don't have to look for 10 minutes when something went wrong. This is a lot more efficiënt than Jshint.

##### The configuration i'm currently using:
```
{
    "env": {
        "browser": true,
        "commonjs": true,
        "es6": true
    },
    "extends": "eslint:recommended",
    "globals": {
        "Atomics": "readonly",
        "SharedArrayBuffer": "readonly"
    },
    "parserOptions": {
        "ecmaVersion": 2018
    },
    "rules": {
        "indent": [
            "error",
            "tab"
        ],
        "linebreak-style": [
            "error",
            "windows"
        ],
        "quotes": [
            "error",
            "single"
        ],
        "semi": [
            "error",
            "never"
        ]
    }
}
```

## Important extensions i'm using
- Gitlens
- Debugger for Chrome
- Live server
- Pug / Jade support
- Eslint
