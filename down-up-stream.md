---
published: true
title: down/up stream
layout: post
tags: [js]
categories: [js]
---

``` javascript

'use strict'

function func1(next) {
    console.log('-> 1')
    next()
    console.log('<- 1')
}

function func2(next) {
    console.log('-> 2')
    next()
    console.log('<- 2')
}

function func3(next) {
    console.log('-> 3')
}

// primative way
let second = function() {
    func2(func3)
}
console.log('\n# primative way')
func1(second)

// dynamic
function compose(mws) {
    let i = mws.length-1
    let pre

    while (i >= 0) {
        pre = cons(mws[i--], pre)
    }
    return pre

    function cons(x, y) {
        return function() {
            x(y)
        }
    }
}

console.log('\n# dynamic way')
compose([func1, func2, func3])()

```