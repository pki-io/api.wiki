# API Specification Version 1 (draft)

## General

### Problems

* Incomplete
* Lots and lots of calls and signature verifications. Trying to be paranoid for now.
* This spec is badly formatted and inconsistent
* Steps might be missing
* Missing basic stuff like creating a CA and Admin users vs Org

### Security

* All service comms over HTTPS with PFS
* Horton Principle

### Authentication Headers

* X-API-ID (aka ENTITY-ID)
* X-API-KEY

## Admin

## Org

## Node

/entity/new

Creates a new entity

/entity/:id/public/*

Publicly available entity document storage

 * all authenticated entities can read
 * authenticated owner can read and write

/entity/:id/private/*

Private document storage

 * only authenticated owner can read and write

/entity/:id/incoming

Queue for receiving documents from other entities (push)

 * all authenticated entities can write
 * only authenticated owner can read and write

/entity/:id/outgoing

Queue for making available to other entities (pull)

 * authenticated and authorized admins can read
 * only authenticated owner can read and write

