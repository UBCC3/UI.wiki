## Content
1. [Framework](#framework)
2. [File Structure](#file-structure)
3. [NgRx](#ngrx)
4. [App State](#app-state)

## Framework
Built with Angular16 using tailwindCSS for styling alongside daisyUI. Colour parameters are set inside tailwind.config file.

## File Structure
The structure of the project is currently set up so that the directories in Features are the routes. Each directory in Features would be the container of that route and would consist of component folder which would contain all the components for that page 

Shared directory contains code (components, models, services) shared across multiple part of the project

Store directory contains all NGRX related code

## NgRx
The overall flow of the state-management will follow:

<img src="https://github.com/user-attachments/assets/5fbeff49-fa30-475c-b106-0b5def527976" width="60%">

## App State

<img src="https://github.com/user-attachments/assets/bf6a01fe-8747-4264-a8ce-b2779c1cb51f" width="30%">

Notification should also be included in the AppState when specifications have been figured out. Can be part of the user state or a separate state.