<img align="left" width="96px" src="img/icons/developers.png"/>

This section provides detailed information about *SCROLL*, its structure and the used technologies. In order to understand how *SCROLL* works we advice you to get familiar with [Scala](http://scala-lang.org/).

## Introduction ##
Under [[Architecture]], a more detailed explanation of *SCROLL*'s architecture can be found.

## Technical Information ##
Internally the following two technical aspects are the most considerable ones. First, making use of the _Dynamic Trait_. All calls to role functions (i.e., functions that are not natively available on the player object) are translated by the compiler using certain [rules](http://www.scala-lang.org/api/current/#scala.Dynamic). These are adjustable resulting in customizable, dynamic role dispatch. Second, applying _implicit conversions_. Scala’s implicit classes allow for packing in player and role objects to compound dynamic types. All important role features are exposed this way, e.g., adding, removing and transferring roles or accessing role functions and attributes.

## Setup Guide ##
Setting up your preferred IDE for the development of *SCROLL* is quite easy, although there are some points you have to take care of. Our [[Setup-Guide]] will help you to get everything right.

## Contribution Guide ##
Please do *Pull Requests* only and ask for a review!

