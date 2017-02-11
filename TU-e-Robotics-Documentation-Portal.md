(Work in progress)
#TU/e Robotics Documentation Portal#
Current primary goal of these pages is to familiarize new people who are interested in TU/e Robotics with (almost) everything they need to know to get started with 'challenges'. A challenge is a prescribed set of tasks that a service robot has to be able to perform. Most challenges are described and explained in the RoboCup@Home rulebook. Take a look in the [2017 Rulebook](http://latex.aslushnikov.com/compile?git=git://github.com/RoboCupAtHome/RuleBook.git&target=Rulebook.tex).

link naar amigo bringup https://github.com/tue-robotics/amigo_bringup

link naar sergio bringup https://github.com/tue-robotics/sergio_bringup

link naar software architecture http://tue-robotics.github.io/software-architecture/

##Software Architecture##
A general overview of all the software repositories involved in making Amigo and Sergio do their things is shown in this figure: The [Software Architecture](http://tue-robotics.github.io/software-architecture/). It clearly shows all the basic building blocks involved. Each block shows the literal names (between brackets) of the repositorie(s) involved.

Before a challenge can be executed the system must be brought into a starting state. Both Amigo and Sergio have their own 'bringup' sequence.
* Amigo: amigo_bringup at <https://github.com/tue-robotics/amigo_bringup>
* Sergio: sergio_bringup at <https://github.com/tue-robotics/sergio_bringup>