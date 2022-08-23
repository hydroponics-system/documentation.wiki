## Table of Contents

1. [User Interface (Web App)](#user-interface)
2. [API](#api)
3. [Database](#database)
4. [Hardware](#hardware)

# USER INTERFACE

Section that will capture the use cases for the ui portion.

## User

#### Login

   <img src="https://user-images.githubusercontent.com/67570772/185639093-eff96477-2a9b-4689-b5eb-3242ee74fe76.png" width="600" height="300">

## System

- Cases for a system to document with respect to the web app.

# API

Section that will capture the use cases for the API portion.

## User Endpoints

- Cases dealing with user creation, getting users, deleting, etc...

## System Endpoints

- Cases for creating systems, maintain, deleting, etc...
- Registering a system:
   - Prompts from the physical hydroponic system will ask the user to authenticate (Login)
   - Then the PiBridge code will make a request to register the system and get a unique uuid for the system.
   - Once the system is registered it will store the uuid and randomly generated password in a encrypted file called `SYSTEM_CREDENTIALS`
   - It will then get a new `System` auth token and clear the users token.
   - Process is complete. A System JWT token is good for 24 hours. If it makes a request and gets an unauthorized, it will re-authenticate and make the 
     request again.

## WebSocket Subscriptions

- Cases for notifications and data transfer.

## Authentication

- Cases on how a user is to be authenticated.

# DATABASE

Section that will capture the use cases for the ui portion.

## Foreign Keys

- Cases on confirming the keys are correctly set up.

## Bandwidth/Data Maintaining

- Cases on how the database will be affected as more data is stored.

# Hardware

- Section that will capture the use cases for the ui portion.
