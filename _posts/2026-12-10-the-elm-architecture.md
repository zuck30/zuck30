---
layout: post
title: "the elm architecture"
subtitle: "model, view, update"
date: 2026-12-10
permalink: /blog/the-elm-architecture/
read_time: "4 min read"
link_text: "read the elm architecture"
---

today i discovered the elm architecture. i read it here: https://guide.elm-lang.org/architecture/. i have written stateful ui before, in react and with redux, and i have felt the pain of state scattered in ten places. this page put words to something i already half knew.

## the pattern

an elm program is always three parts:

- **model** - the state of the application
- **view** - a way to turn that state into html
- **update** - a way to update the state based on messages

the loop is simple. the view shows html on screen. the computer sends back messages, like "they clicked a button". update takes the message and the old model and returns a new model. then view runs again. wait for input, update the model, view it, repeat.

what i like is that everything is a pure function. update does not reach into the dom or a database. it takes a message and a model, and returns a model. view takes a model and returns html. no hidden mutation. you can test the whole app by calling functions with values.

## the counter

the guide starts with a counter. the model is just an int. the messages are Increment and Decrement. update is a case expression over the message. view is a div with two buttons and the number. and main wires it together with Browser.sandbox { init = init, update = update, view = view }.

i kept looking at how small it is. no framework, no lifecycle methods, no this. the whole program fits in your head.

## why i care

redux was inspired by this. and many tools i use daily carry the same dna: one state tree, messages or actions, pure reducers, and a view that is a function of state. i have been doing this in my own projects without naming it.

the other thing i respect is the compiler. elm is strongly typed, and if the model is a type and the messages are a type, the compiler can tell you every case you forgot to handle. a case over Msg must handle every Msg. no silent fallthrough, no undefined is not a function at midnight.

i am not switching to elm tomorrow. but this is the kind of idea worth carrying into any frontend: keep state in one place, describe changes as data, make the view a function of state, and let the loop do the rest.

the guide is at https://guide.elm-lang.org/architecture/. read it. it is short.
