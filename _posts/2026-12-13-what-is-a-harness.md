---
layout: post
title: "what is a harness"
subtitle: "the thing between the model and the work"
date: 2026-12-13
permalink: /blog/what-is-a-harness/
read_time: "5 min read"
link_text: "read what is a harness"
---

i keep having this conversation. someone says "qwencode is a harness" or "opencode is just a wrapper", and we spend ten minutes arguing about words. theo browne wrote the cleanest explanation i have read, at https://t3.gg/blog/post/what-is-a-harness, and it was originally a thread on x. this post is me writing down what stuck, with his diagrams. the thinking is his, not mine.

<p align="center">
  <img src="{{ '/assets/blog/what-is-a-harness/cover.jpg' | relative_url }}" alt="interface vs harness" width="800">
</p>

## humans use interfaces

people do not use computers by writing code. they use an interface: a terminal, a website, an app. someone wrote the code once, and gave everyone buttons and commands to reach it. opencode in the terminal is an interface. a browser is an interface. a chat app is an interface.

the human only sees the interface. the code underneath is hidden.

## llms use harnesses

an llm only generates text. to do anything real it needs tools: read a file, edit a file, run bash, search the web. but the model cannot click a button. it can only write text.

so we agree on a text format that says "run some code": something like `<read_file name="README.md">`. the model writes that. but writing it changes nothing, the same way typing on a keyboard with the computer off changes nothing. something has to read that text, notice it is a tool call, run the right code, and send the result back.

that thing is the harness. theo lists what it needs:

- tools that can actually do things
- a syntax for calling them in plain text
- a parser that recognises the syntax and runs the code
- a way to hand the result back to the model
- a list of the available tools, with descriptions of how to use them

five pieces. no magic in between.

<p align="center">
  <img src="{{ '/assets/blog/what-is-a-harness/interfaces-and-harnesses.png' | relative_url }}" alt="humans see interfaces, llms see harnesses" width="800">
  <br>
  <sub>humans see interfaces, llms see harnesses. diagram by theo browne, t3.gg.</sub>
</p>

## opencode is two things

opencode is not one thing. it is an interface and a harness. the terminal ui is the interface. the part that talks to the model and runs the tools is the harness, and it sits underneath. qwencode, kilocode and mimocode follow the same shape: an interface wrapped around a harness.

this is why the confusion exists. the app bakes the harness in, so from the outside you only see one thing. but the harness is a separate piece, and it can be shipped inside other apps. that is how different coding agents end up running the same engine underneath, and why the same model can feel like a different worker depending on which one you launch.

## the kitchen

the comparison i liked most: a harness is a kitchen, and an llm is a chef. the kitchen has pots, pans, knives, blenders. no kitchen has everything every chef wants, so good harnesses let you bring your own tools. most of the important tools still come from the harness itself. opencode ships a solid set out of the box, qwencode, kilocode and mimocode ship their own flavours, and smaller harnesses ship very little.

the line theo draws is that the human and the model cannot see or touch the tools directly. the harness is what exposes them to both sides.

<p align="center">
  <img src="{{ '/assets/blog/what-is-a-harness/tool-plane.png' | relative_url }}" alt="the tool plane sits above the human and llm layer" width="800">
  <br>
  <sub>the tool plane sits above the human and llm layer. diagram by theo browne, t3.gg.</sub>
</p>

## tools vs mcps

tools are "run this code here to do a thing". mcps are "make a request somewhere else to do a thing". tools bring the code with them. mcps let the code live somewhere else and the model just calls it. most of the time you use an mcp to give a model data: your email, your analytics, your files.

to keep the kitchen: tools are the utensils, mcps are more like recipes. a recipe tells you how to do something but it is not the thing itself.

<p align="center">
  <img src="{{ '/assets/blog/what-is-a-harness/tool-and-data-planes.png' | relative_url }}" alt="tool plane, human and llm layer, and data plane" width="800">
  <br>
  <sub>tool plane, human and llm layer, and data plane. diagram by theo browne, t3.gg.</sub>
</p>

## an agent is the combination

this is the sentence i wish i had years ago: an agent is an llm plus a harness. the model generates text, the harness does the work. neither is an agent alone. different agents are often just different harness configurations: different tools, different instructions, different mcp servers.

theo's own example is t3 code, which is not a harness. it is a restaurant that lets you bring whatever kitchen you want. the cookbook it hands to the kitchen is an mcp, so the chef can read it or ignore it.

<p align="center">
  <img src="{{ '/assets/blog/what-is-a-harness/t3-code-mcp.png' | relative_url }}" alt="t3 code exposing features over mcp" width="500">
  <br>
  <sub>t3 code exposing its own features over mcp. diagram by theo browne, t3.gg.</sub>
</p>

## why i care

in tanzania i bootstrap everything. i pay for deepseek tokens, and i move between opencode, qwencode, kilocode and mimocode depending on the task. the same model feels different in each one. that difference is not the model. it is the harness: which tools it exposes, how it describes them, how it loops, how it hands results back.

before i read this i thought of the harness as plumbing. now i think of it as the part that decides what the model is allowed to become. a weak harness makes a strong model feel useless. a good one makes a cheap open model feel like a capable engineer.

## read the original

the full piece is at https://t3.gg/blog/post/what-is-a-harness and theo is on x at https://x.com/theo. if you have ever argued about what counts as an agent, read it once. he also wrote it because he was tired of explaining it, and after reading it i understand why.

credit to theo browne for the framing, the five requirements, the kitchen, the restaurant, and all the diagrams used here. i just translated it into my own context and my own tools.
