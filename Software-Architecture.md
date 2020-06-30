## Software Architecture

<p align="center">
    <img src="img/uceasy_architecture.png" height="500px">
</p>

UCEasy has an extensible software architecture that makes use of [Desing Patterns](https://sourcemaking.com/design_patterns), most notably the [Facade Pattern](https://sourcemaking.com/design_patterns/facade).<br>
This diagram doesn't following any specification (like UML), it is the author's interpretation of how the architecture would look like.<br>

[Facade](https://github.com/uceasy/uceasy/blob/master/src/uceasy/facade.py) is where most of the logic about the pipeline execution is. The idea is to add new facades in the future as different kinds of UCE analysis start to come up. And by using the abstract class we are applying _Dependency Inversion_, a concept introduced by Robert C. Martin (Uncle Bob) in his book _Clean Code_. It also is the letter I in the SOLID principles.<br>
As a consequence this is the part of the code where there is a predominantly _Object-Oriented Programming_ style as oposed the majority of the code base with a more or less _Functional_ style.
