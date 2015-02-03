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

### Common

#### Create

    /entity/create

Creates the entity

#### Rotate key

    /entity/:id/rotate-key

Changes the API authentication key

#### Public

    /entity/:id/public/:name/(count/list/create/update/delete)

Publicly available entity document storage

 * all authenticated entities can read
 * authenticated owner can read and write

#### Private

    /entity/:id/private/:name/(count/list/create/update/delete)

Private document storage

 * only authenticated owner can read and write

#### Incoming

    /entity/:id/incoming/:queue/(count/pop/push)

Queue for receiving documents from other entities (push)

 * all authenticated entities can write
 * only authenticated owner can read and write

#### Outgoing

    /entity/:id/outgoing/:queue/(count/pop/push)

Queue for making available to other entities (pull)

 * authenticated and authorized admins can read
 * only authenticated owner can read and write

## Entities

* admin
* root
* org
* ca
* node
* pairing-key