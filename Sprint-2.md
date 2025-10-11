Project KANBAN with issues and milestones: https://github.com/orgs/Moviles-202520/projects/1

# Business Questions:
1. TYPE 2: What percentage of users who start writing a comment or rating actually complete and submit it? 

Justification: High abandonment rates indicate UX friction points that prevent users from contributing valuable ratings, directly impacting the quality and quantity of our verification data.

2. TYPE 2: How does the implementation of category-based filtering features impact session length? 

Justification: Category filters help users find relevant content faster, and measuring their impact on engagement helps validate whether personalization features improve user satisfaction.

3. TYPE 3: Which news categories consistently show the highest level of polarization in user ratings?

Justification: Highly polarized categories may need special moderation features, additional fact-checking resources, or different UI treatments to encourage more balanced discussions.

4. TYPE 5: How does the distribution of veracity ratings for a single article change over time (e.g., first 24 hours vs. first week)?

Justification: Early rating patterns help improve real-time content recommendations for users, while the temporal data provides valuable insights to news organizations about how public opinion evolves.

5. TYPE 1: What is the average session duration for users across different device types and operating systems?

Justification: Session duration varies significantly across platforms, and this data helps prioritize development resources and optimize the user experience for our primary user devices.

# Analytics Pipeline:

You can see the repo for the analytics pipeline here: https://github.com/Moviles-202520/Sprint-2-Analytics

The analytics pipeline will follow a pipes and filter style, in which data will flow through various stages and be processed. From the Supabase backend database, following a python project which will process the data, and finally reaching a PowerBI file that will present the data in a dashboard for answering the business questions.


* This repository consists on the analytics pipeline composed by a jupyter notebook. And a dashboard made in power Bi
* The BQ that is being answered by this analytics pipeline is: Which news categories consistently show the highest level of polarization in user ratings?
* In this Jupyter Notebook we extract the two tables of the database interested in: Categories and News_items. Apply transformations needed and export new csv files
* In the dashboard there are four tables. That help us as a team analyze and answer the question.
* The first one is an average of the reliability rating posted by users. If a category has a low average on reliability it is posible that the category shows high levels of polarization
* The second metric shows the average amount of comments per news_item by category. This helps us by showing which category users engage more with generally with more engagement comes more polarization
* The third one displays the amount of news flagged as fake or truthfull by category- The category that has the greatest amount of fake news tends to be the more polarized one
* Finally the dashboard shows the amount of news flagged as manipulated or clean by category. The category that has the greatest amount of manipulated news tends to be the more polarized one



<img width="832" height="217" alt="image" src="https://github.com/user-attachments/assets/e18ccad9-47b1-4930-a735-18fc22470e9e" />

<img width="1181" height="749" alt="image" src="https://github.com/user-attachments/assets/f8dea84f-7dd5-4c03-b265-3b18bba48584" />

<img width="1291" height="723" alt="image" src="https://github.com/user-attachments/assets/812071d3-9537-4829-8e20-4758c423f070" />


# Architectural Design:
## 1. UML Diagram: 

This diagram presents the conceptual entities that will interact in our system. This is not a class diagram, as we don't know yet the detailed implementation of the real code classes. This is just conceptual and will serve as an input for the database diagram.

<img width="1402" height="800" alt="image" src="https://github.com/user-attachments/assets/d1d9b89b-2ff4-4984-8b4a-8e669b9dc692" />

## 2. Entity-Relationship Diagram: 

This diagram contains all the tables that will be implemented in Supabase as a backend service, using PostgreSQL, with their corresponding constraints, keys, relationships and attributes.

<img width="1447" height="500" alt="image" src="https://github.com/user-attachments/assets/4d010ca0-4025-48c1-bc99-7f3ae523893b" />

## 3. Deployment Architecture Diagram: 

This diagram contains a general overview of the system context, how the different components are going to interact, and the architectural style followed (MVVM). Inside the Android Application we are going to implement 5 different architectural patterns: 
1. MVVM, which is the pattern suggested by Google for the interaction between the GUI and the business logic.
2. Observer, because the View part constantly observes livedata from the ViewModel.
3. Singleton, because the Model part will serve as a unique access point for remote data.
4. Repository, because the Model part will invoke external services from Supabase and internal storage from local DAOs.
5. DAO, which are the classes needed for managing a local offline repository. 

<img width="1120" height="492" alt="image" src="https://github.com/user-attachments/assets/e05d177f-9356-45e2-8ab4-c4117018cbb1" />


# Implemented Features:

* Repositorio del proyecto de Kotlin: https://github.com/Moviles-202520/Sprint-2-Kotlin
* Repositorio del proyecto de Flutter: https://github.com/Moviles-202520/Sprint-2-Flutter

## Functionalities:
### 1. Sensor - Huella:

* Kotlin:
<img width="362" height="674" alt="image" src="https://github.com/user-attachments/assets/91e3763b-c92c-4030-8f6d-ca18aef8ad5e" />

* Flutter.

### 2. BQ2 - Sprint 1: 

Esta funcionalidad se implemento en el backend al recopilar datos de las categorias visitadas, los filtros aplicados y la duracion de la sesion.

<img width="981" height="448" alt="image" src="https://github.com/user-attachments/assets/1c374d32-58c7-4682-b96d-ac0ebd7f255f" />

### 3. Context aware - Brillo pantalla:

* Se implemento solo en Flutter 

### 4. Smart features - Persistencia al estar offline

* Se implemento solo en Flutter, utilizando persistencia local para guardar los comentarios.

### 5. Authentication - Vista login: 

Esta funcionalidad se implemento en ambas plataformas con las views de login y register.

### 6. External services - Supabase API: 

Para todo el funcionamiento de la aplicacion se utilizaron servicios externos de Supabase (aparte del modulo del authenticator).

<img width="1522" height="969" alt="image" src="https://github.com/user-attachments/assets/68f6f7fc-4ae5-411e-9352-de6f19c8fdb4" />


## Views:
### 1. Login + register:
#### Kotlin:
<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/1f1576e2-21c2-4091-b43d-902fe3c06104" />

#### Flutter:
<img width="407" height="932" alt="image" src="https://github.com/user-attachments/assets/a8f6f3d3-6a04-4942-8ada-0d99404213d5" />


### 2. Feed:
#### Kotlin:
<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/b6c00777-0fff-4b85-b93b-5c68eeb6ef2f" />

#### Flutter:
<img width="914" height="886" alt="image" src="https://github.com/user-attachments/assets/846f6ed6-7582-4eed-9a4c-4182a4b58473" />

### 3. Detalle noticia+Sección comentarios:
#### Kotlin:
<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/2a848d67-5ab4-44cd-9d33-ed40688a4608" />

#### Flutter:
<img width="901" height="910" alt="image" src="https://github.com/user-attachments/assets/804ef64e-509c-4f5b-989f-f5384df356d5" />
<img width="860" height="915" alt="image" src="https://github.com/user-attachments/assets/a1c61320-6e68-4f8c-b703-5ef5d88ab5e7" />

# Ethics Video
[Link](https://youtu.be/dujMkGjRquE)
{{#ev:youtube|dujMkGjRquE}}
