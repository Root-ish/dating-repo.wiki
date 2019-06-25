The was always one of things I didn’t understand, I had it but I didn’t know way. In this project it became clear to me. The linter is used for getting a persons coding style synchronised to that of the team. For instance if the team made a rule in the linter saying “ We use only spaces, no tabs” The linter would recognise if somebody used spaces and point that out. 

The main feature why people uses linters is because the linter detects errors and potential problems in code. Very useful!

## JSLint
[JSLint: The JavaScript Code Quality Tool](https://www.jslint.com)
The very oldest linter. It’s very plug and play but this means you have to sacrifice the configurability of the rules. JSLint isn’t good documented and the community is very small. All in all not my favourite…

## JSHint
https://jshint.com/about/
JShint is the bigger brother ( fork ) of JSLint. It’s more configurable and has more support for ES6 and frameworks.  Unfortunately I really didn’t like their documentation. It’s short and doesn’t explain a lot. The community is bigger than that of JSLint. Overall it looks good but it lacks the feature were you can add your own rules. This made me decide not to go for JSHint.


## ESlint
[ESLint - Pluggable JavaScript linter](https://eslint.org)
ESLint is the most recent linter, custom rules can be added and is perfectly comparable with ES6. It has a large community and is updated frequently. I discovered Airbnb and Google even have shared their own .eslintrc files. As Airbnb is often involved in the best practices it only makes sense choosing ESLint as well as the special configurations for React and Angular frameworks. ( ESLint is the only linter supporting JSX ) As this is the most recent linter Barney Stinson would have said “New is always better”

![](https://github.com/Root-ish/dating-repo/blob/master/repo-files/images/barney.gif)

## .eslintrc
For the team project we used the following rules : 
```
module.exports = {
    "env": {
        "browser": true,
        "commonjs": true,
        "es6": true,
        "node": true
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
        "semi": [2, "always"],
        "quotes": [2, "double"],
        "no-var": [2],
        "arrow-body-style": [2, "as-needed"],
        "prefer-arrow-callback": 2,
        "prefer-destructuring": 1,
        "new-cap": ["error", {"newIsCap": false}],
        "space-before-function-paren": [2, "never"],
        "space-before-blocks": [2, "always"]
    }
};
```
With this file we make the rule to prefer arrow functions and es6.
This is also the configuration I used in my own personal project.
