# How to structure Knowledge?
_Author [Slava Zemlianskyi](https://www.linkedin.com/in/zemlianskyi/), published 2026-12-26 in [Arina Knowledge](https://github.com/arina-network/arina-knowledge)_

_How to organize Knowledge in a Git repository._

![Hunter (a cat) jumps upwards a crow diving from a tree.](/articles/images/hunter-and-crow-in-the-park.png)

## From text to formal descriptions

When we try to explain what we know to someone else, we usually use language.
We describe the structures we interact with, what we can observe, the ways in which we can act, and how we make decisions.
We assemble words into sentences and sentetences into paragraphs to build a narrative about some area of knowledge. 

On the receiving end of this communication, when we learn something new, we compare our experiences, recognize patterns, and discover which differences matter.
We structure what we are learning in different ways — by writing notes on paper, drawing diagrams, or adding articles to a knowledge base.

There are several common techniques that we can use to organize our knowledge:
- **Taxonomies** arrange categories in a hierarchy, from general to specific.
- **Ontologies** formally define the concepts in a domain and the relationships between them.
- **Concept maps** use labeled links to show how ideas relate to one another. 
- **Knowledge graphs** record facts about people, places, events, and other entities by linking them through named relationships.
- **Tags** let us group the same material in several ways, by topic, location, or time period.

Each of these techniques helps us structure certain aspects of our knowledge, with varying degrees of formality.
A tree allows us to organize objects into a strict hierarchy of parent-child relationships. 
A graph allows us to define relationships between objects, including those belonging to different levels of the hierarchy.
Tags allow us to add a simple and effective layer of categorization to a tree or graph.

Each of these techniques helps us organize knowledge in some formal way, but none of them provides a universal set of rules for describing every aspect of the world.
Let's see how a **Knowledge as Code** approach allow us to combine the best features from these techniques with the semantic of natural language and store structured knowledge in a **Git** repository.

## Who does What and Why

Everyone who develops software is familiar with two processes: infrastructure maintenance and software deployment.
Whether you develop a small application as a hobby or build a complex system for thousands of customers, you need to maintain the infrastructure on which your software runs and deploy new versions of your software.
How can we structure our knowledge of these processes?

First, we must identify the actors involved.
An **Actor** is anyone or anything that uses the **OCA loop** (Observe-Compute-Act) for processing information and making decisions.
It can be a person, or a software system, or a group of people, such as a team or a company.
In a small project, one person can perform many roles. In a large organization, many people can perform the same role.

Let's start by identifying the Actors involved.

> # actor `System`
> ## description
> Processes incoming information, makes decisions according to predefined rules, and performs actions on behalf of its users.

> # actor `User`
> ## description
> Interacts with the _System_ to achieve personal or business goals.

> # actor `Infrastructure Engineer`
> ## description
> Creates, configures, and maintains the environments in which the _System_ operates.

> # actor `Software Engineer`
> ## description
> Develops, modifies, and deploys the _System_ to meet changing requirements.

> # actor `Quality Engineer`
> ## description
> Evaluates the quality of the _System_, identifies defects, and verifies that it meets specified requirements.

> # actor `Support Representative`
> ## description
> Helps _Users_ resolve problems, collects feedback, and communicates planned changes and service interruptions.

We can place these Actor descriptions in an `actors` folder as `.md` files:
- `system.md`
- `user.md`
- ...

Second, we must understand who will act and why. 
We can describe high-level goals as **Actor Stories** using the following format:

> **As** an Actor  
> **I want to** do something  
> **So** I or another Actor can achieve a desired outcome

Let's describe the main actor stories for maintenance and deployment. Notice that the Actor performing an action and the Actor benefiting from it can be different.

> # actor story `Configure a Development Environment`
> **As** an _Infrastructure Engineer_  
> **I want to** configure a development environment  
> **So** a _Software Engineer_ can develop and test the _System_.

> # actor story `Verify a Version of a System`
> **As** a _Quality Engineer_  
> **I want to** verify that a new version of the _System_ meets the specified requirements  
> **So** a _Software Engineer_ can make an informed deployment decision.

> # actor story `Deploy a System to a Production Environment`
> **As** a _Software Engineer_  
> **I want to** deploy a verified version of a _System_ to a production environment  
> **So** _Users_ can benefit from new functionality and bug fixes.

> # actor story `Announce Maintenance or Deployment`
> **As** a _Support Representative_  
> **I want to** inform _Users_ about planned maintenance or deployment  
> **So** _Users_ can plan their work accordingly.

> # actor story `Report Unavailability`
> **As** a _System_  
> **I want to** to detect and report the unavailability of one of my component  
> **So** an _Infrastructure Engineer_ can investigate the problem and restore the service.

> # actor story `Report a Problem`
> **As** a _User_  
> **I want to** report a problem with the _System_  
> **So** the _Software Engineer_ can investigate and resolve it.

We can place these actor stories in an `actor-stories` folder as `.md` files:
- `configure-development-environment.md`
- `verify-version-of-system.md`
- ...

## What do Actors interact With

When Actors perform something they interact with **Structures** and uses **Categories** for simple classifications of objects.

// TODO describe structure and category

## Where do Actors Act

// TODO describe model and space

## How do Actors make Decisions and Act

// TODO describe process

## Structure of a Git repository 

```
 /infrastructure  
 ├── /actors  
 │   ├── system.md  
 │   ├── user.md  
 │   ├── infrastructure-engineer.md  
 │   ├── software-engineer.md  
 │   ├── quality-engineer.md  
 │   └── support-representative.md  
 └── /actor-stories  
     ├── configure-development-environment.md  
     ├── verify-version-of-system.md  
     ├── deploy-system.md  
     ├── announce-maintenance.md  
     ├── report-unavailability.md  
     └── report-problem.md
```
