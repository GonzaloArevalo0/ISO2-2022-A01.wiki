# As a group
Trace of the workflow
When doing the iterations, we have used the concept of iterative and incremental. In addition, for a better understanding we have decided to make one component in each iteration, as we can see in this table:

In each row we include the new classes or the ones modified

columna de paquete
hacer diagrama de componentes, cada componente va a tener varios paquetesy cada paquete varias clases
hacer paquete de persistencia, utiles(leer por teclado, y metodos basicos) que se van a air reutilizando
cuando integramos es por ej hacer un objeto de una clase de otro paquete

podemos tener del c1 el paquete de presentacion, logica de dominio y persistencia. Igual para el paquete 2, 3 ... y del c1 y c2 persistencia van a importar del paquete peristencia.agenteDB (reutilizamos)

Poner consejos para los del año que viene en la opinion

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/TablaGeneral.PNG)

As a group, we have found this project a good way to understand all the processes in the production chain of real and quality software. Throughout the project, we have overcome different issues as best we could, but at this point, we have realized that our approach in certain phases was not ideal. 

Having completed the different phases of the UDP, we would like to point out the different aspects where we believe, according to our current knowledge, that we should have taken a different approach.

COMPONENTS AND GENERAL PARADIGM

When we started the project, we understood the design of the project according to our experience, adding every new functionality needed into the diagrams (see in the iterations). But at this point we know that we had to handle this design part from a **component and package paradigm**. Thanks to this, we could combine in a more efficient and realistic way all components developed in each iteration to really implement the functionalities of the system. This issue should be handled in the planning phase, for that reason, this problem affects every phase of UDP in our project.

An example of this, will be the functionality of "Offers to pilgrims management", in iteration 4, where we could have created a component named "Offers" which would have a dependency with the component "Profile" ideally developed in iteration 2 and with a "Persistence" package including a database agent. These three combined will represent the goal functionality. The following is a vague representation of more or less what would be the ideal design representation.

*Note: This diagram does not include all the necessary classes, its just for the sake of understanding and making a simple example.*

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/Design.PNG)


PULL REQUESTS

Also, extending the point before, we did not really understood the importance of adding the new components made in each iteration when we finish it, in order to have the possibility to use them in the creation of new functionalities.

Overall, we took different approaches based on our inexperience that affected the whole project. This subject practice helped us to understand the importance of a good planning and how can it affect the workflow of a project, along with all the UDP phases. With the experience and knowledge we acquired during the course, we could definitely make a similar project in a more efficient way having a more valuable product.


# Individually


## Gonzalo Arévalo
### Individual score
### What have I improved as software engineer?

## Gonzalo Gómez
### Individual score
### What have I improved as software engineer? 

## Alejandro
### Individual score
### What have I improved as software engineer?  

## Lucía
### Individual score
### What have I improved as software engineer? 

## Jakub
### Individual score
### What have I improved as software engineer? 


# My perception and assessment of the course