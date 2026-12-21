---
layout: post
title: "Alberta ML-1 Definitions"
author: "Karthik"
categories: journal
tags: [documentation,sample]
---

Link to the Alberta Machine Learning Course: [Link](https://www.coursera.org/specializations/machine-learning-algorithms-real-world). 

**ROUGH NOTES (!)**    
Updated: 22/12/2026

<h1 style="color: green;"> Course 1. Introduction to Applied Machine Learning </h1> 

<h1 style="color: green;"> Introduction </h1>  

We will consider Applied Machine Learning. 

There will be some theory, but the emphasis will be on how we use machine learning.  

There will be just enough theory to understand what's going on and why we're doing certain things. 

We will consider examples. We will see what works, the common mistakes, etc. 

### [Course 1. General Intro]

Course 1 is a general introduction to machine learning. We will go over the big concepts for a successful machine learning project. 

We will look at key terms, and how to come up with good machine learning problems. 

### [Course 2. Supervised Learning]

In Course 2, we will use a particular kind of machine learning, namely supervised learning. We will use supervised learning to explain the technical details of building and using a model. 

We will discuss several algorithms used for classificiation, and test them out. We will do some math and programming in python. We will learn how to evaluate our system so that we can be confident that it will do what we want it to do. 

### [Course 3. Data] 

In Course 3, we will talk about Data. 

Data is critical to machine learning. Data preparation is critical for real world applications. 

We will consider how cleaning data, and feature engineering. 

We will consider how they have huge impact on an ML model's success. 

### [Course 4. Performance] 

In Course 4, we will look at ways to get a better performance from machine learning systems. 

We will think about design choices that make a model perform faster or more accurately.

We will think about how our machine learning system impacts our business, and how to set up a machine learning project to succeed. 

### [Goal] 

We will be able to: 

* Identify machine learning problems. 

* Identify different ways of turning business objectives into good machine learning projects. 

* Understand importance of good data, and practice identifying and refining data sources. 

* Practice anticipating and mitigating common pitfalls in applied ML. 

<h1 style="color: green;"> Introduction to Course 1. </h1>

We will look at the big concepts of machine learning. 

We will understand what's really important when considering a machine learning project. 

We will focus on the practical, applied aspects of doing machine learning.

We will consider lots of examples to ground our understanding. 

### [Overview of Course 1] 

**Three types of machine learning.** 

In Course 1 we will first consider three types of machine learning. 

We will consider key definitions, and important similarities and differences, in the three types of machine learning. 

**Machines vs Humans.** 

Then, we will consider how machines think differently than humans. 

We will consider how some of those differences might be important in a business context. 

**Data.** 

Then we will consider data required for a machine learning project. 

We will consider data source, quantity, quality, and how to put data into a form usable for machine learning. 

**Machine Learning Project Lifecycle.**

Then we will look at the big picture of the machine learning project lifecycle. 

We will consider developing a good definition of a problem, and evaluating whether our project is meeting technical and business objectives. 

<h1 style="color: green;"> What is AI and ML? </h1> 

We're going to define artificial intelligence and machine learning, and provide examples so we can tell them apart. 

Sometimes artificial intelligence and machine learning are used interchangeably and that can lead to confusion.  

Artificial Intelligence (AI) is the discipline with the broadest definition. 

### [Artificial Intelligence]

**ARTIFICIAL INTELLIGENCE.** 

**Artificial Intelligence is about finding solutions to specific tasks without the solution being explicitly programmed.**

**Example 1: Search**

 Computers only do what you tell them to. You have to program each step exactly. 

Say you wanted to get a robot to get through this maze. 

<div align="center">
    <img src="https://d.l3n.co/HzenCAMR.png"/> 
</div>

If we really wanted to get through this maze and only this maze, we could figure out the best path ourselves and then program each and every step. 

<div align="center">
    <img src="https://d.l3n.co/5IkItWFB.png"/> 
</div>

This works until the maze changes. What happens if you don't know the best path? 

Then we need to create a different kind of instruction. Instead of telling each step explicitly, we have to program a general procedure to find solutions to these kinds of problems. 

Procedures are called algorithms. Breadth first search, Depth first search, and A star are famous path finding algorithms. 

**ALGORITHM.**  

**An algorithm is a precise procedure for accomplishing a task.**

In fact, when we're trying to find what actions to take to get to a predetermined goal and we can see the results of every action, it's called Search. It is one of the fundamental subfields of AI.

**SEARCH.**

**Search is a subfield of AI concerned with finding the optimal path from start to goal given fully specified transitions.**

**Example 2: Expert Systems** 

Expert systems are another example of classic AI. Expert systems are programmed to use ​logical reasoning to answer questions.

To build a specific expert system: 

A knowledge engineer talks to a human expert and ​tries to encode everything they know in pure logic.

This encoding will have two components, ​a list of facts about the world ​and rules about how those facts interact. ​These two components form a knowledge base.

Once you have the knowledge base, ​the expert system uses the rules of logic ​to find answers to users questions. ​

<div align="center">
    <img src="https://a.l3n.co/DvAUfOW9.png"/> 
</div>

Expert systems are powerful tools, but they aren't as common now. 

Here are a few reasons expert systems aren't as common: 

* People are not that ​good at understanding why they do the things they do. ​So the human expert might be wrong about things.


* It is really hard to come up with ​strictly black and white logical descriptions ​of every little thing. ​So the knowledge engineer has a tough job. 


* When we try to encode what humans say they ​do into purely logical terms, ​we create brittle systems that ​don't end up behaving as we expect. 

### [Is this Intelligence?] 

The old joke is that people think a task requires intelligence only until a computer can do it, then it must be easy. 

We will avoid getting hung up on what intelligence really means. 

Instead, we talk about finding solutions to specific tasks without the solution being explicitly programmed.

### [Machine Learning]

**MACHINE LEARNING.** 

**Machine Learning is about generalizing from data.**

**(Personal: Machine Learning is about generalizing from data, making predictions on unseen data.)** 

<div align="center">
    <img src="https://b.l3n.co/CFhNVKD3.png"/> 
</div>

Machine learning is a subset of AI. 

Machine learning uses data, whether stored in a file or collected by interacting with the world. 

Machine learning is about algorithms that find patterns and use those patterns to guess well on examples we haven't seen yet. 

**Example 1: Sorting into Categories** 

One simple kind of machine learning is classification, where the system sorts examples into categories. 

For eg, quality control on a factory line, sorting chocolates by kind, labeling images of cats, etc. 

**Example 2: Predicting Numbers** 

Another kind of machine learning involves predicting numbers. 

Predictions might be about the future like estimating travel time in a map application, predicting how long before factory equipment needs maintenance, etc. 

Predictions might also be about something hard to measure directly, like the charge left in a battery, the potential results of an invasive medical test, etc. 

**Example 3: Sequential Decision Making** 

Another kind of machine learning is sequential decision making. 

Just like in search algorithms, decision making algorithms choose what actions to take in different situations. 

Unlike search algorithms, sequential decision making algorithms react to changes. 

We can't guarantee perfection of course. 

<div align="center">
    <img src="https://a.l3n.co/wjSEB7ac.png"/> 
</div>

### Tldr 

AI is the general discipline where we program the computer to adjust it's behaviour rather than explicitly programming the behaviour itself. 

ML algorithms are AI algorithms where the process of discovery is based on data.

<h1 style="color: green;"> What about Data Science? </h1> 

We will define Data Science, and compare it to Machine Learning. 

We will provide examples, to understand the differences and the overlap between machine learning and data science.

They both rely on data and statistics. They're separate but overlapping disciplines. 

<div align="center">
    <img src="https://d.l3n.co/6ZN0QZY9.png"/> 
</div>

Data science is the intersection between statistics, programming, and domain knowledge. 

<div align="center">
    <img src="https://c.l3n.co/ijfw6zJo.png"/> 
</div>

**DATA SCIENCE.**

**Data science is about extracting insights from data.** 

Machine learning is about generalizing from data. 

In machine learning, we want to build systems that guess well on examples they haven't seen. In other words, we want the computer to build it's own question-answering machine, rather than having to answer the questions for every possible example ourselves. 

**Example: Playing Poker** 

Consider two approaches to solving the game of two player limit Texas hold 'em. 

**Data Science approach: Poker playing bot** 

Consider a Data Science approach to building a poker playing bot. 

We can look at archives of human expert games. We can use statistical tools to determine what those humans have done. 

We may uncover interesting and previously unknown techniques by doing data analysis. We can use our insights to define the behaviour of our poker bot. 

Ideally, our bot will then imitate excellent human play. But it is unlikely to do a lot better. Also it may not have any way of dealing with completely novel situations. 

**Machine Learning approach: Poker playing bot** 

Consider a Machine Learning approach to building a poker playing bot. 

We build a bot that plays the game, maybe even poorly. 

It may analyze human records and pull patterns from there, or it may just play billions of games against itself. It is not restricted to copying what was done before. 

Machine learning techniques led to the development of Cephenus the best Texas hold 'em bot, and DeepStack the first no limit bot to achieve superhuman play. 

**Tldr** 

Machine learning uses data, but isn't limited to copying data. 

Machine learning systems always create a question answering machine. 

A data scientist may use the insights they have found to create a question answering machine. Machine learning systems always create a question answering machine. 

A machine learning system may provide explanations of the insights they use. Data science is about providing those insights to humans. 

Data science is focused on using human expertise to better understand the data you have. 

Machine learning is focused on building question answering machines, to make predictions on unseen data. 

Hence Machine Learning and Data Science are complimentary fields. 






















​














​







