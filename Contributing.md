## Introduction

Since UCEasy has a relatively and small code base it should be pretty straight-foward to understand it. If you have any question or missing feature from PHYLUCE you think its worth adding to UCEasy feel free to open an issue and we'll discuss about it.

## Development Setup

Create a fork of this repository and clone it to your local machine.
```
$ git clone https://github.com/<your username>/uceasy
```

For dependency management we use a tool called [Poetry](https://python-poetry.org/). After installing it run the following commands in the root of the repo.
```
$ poetry install
$ poetry shell
```

Finally to run the tests, use pytest.
```
$ pytest tests/
```
You can now make the changes in your repo and send PRs to this one.

## Software Architecture

<p align="center">
    <img src="img/uceasy_architecture.png" height="500px">
</p>

UCEasy has an extensible software architecture that makes use of [Desing Patterns](https://sourcemaking.com/design_patterns), most notably the [Facade Pattern](https://sourcemaking.com/design_patterns/facade).
This diagram doesn't following any specification (like UML), it is the author's interpretation of how the architecture would look like.

[Facade](https://github.com/uceasy/uceasy/blob/master/src/uceasy/facade.py) is where most of the logic about the pipeline execution is. The idea is to add new facades in the future as different kinds of UCE analysis start to come up. And by using the abstract class we are applying _Dependency Inversion_, a concept introduced by Robert C. Martin (Uncle Bob) in his book _Clean Code_. It also is the letter I in the SOLID principles.<br>
As a consequence this is the part of the code where there is a predominantly _Object-Oriented Programming_ style as oposed the majority of the code base with a more or less _Functional_ style.