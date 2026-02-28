## Software Design Document

------------------------------------------------------------------------

# 1. Overview

## 1.1 Purpose

This document defines the architecture and design artifacts
required to implement the Cloud-Based Ticket Reservation System using:

-   Android (Java)
-   Firebase

The design strictly follows:

-   Project description
-   Intended users
-   Functional requirements
-   Non-functional requirements (concurrency, availability, simplicity,
    performance)

------------------------------------------------------------------------

# 2. Actors

## 2.1 Customer

-   Register (email or phone)
-   Browse/search events
-   Reserve tickets
-   Cancel reservations
-   Receive confirmation (email or SMS)

## 2.2 Administrator

-   Create events
-   Edit events
-   Cancel events
-   Notify affected users

------------------------------------------------------------------------

# 3. System Architecture

## 3.1 Architecture Style

Client--Cloud architecture with layered structure + MVVM pattern

Layers:

1.  Presentation Layer (Android UI)
2.  Service / Use-Case Layer
3.  Repository Layer
4.  Firebase Backend

------------------------------------------------------------------------

# 4. Component Diagram (PlantUML)

<img width="708" height="738" alt="image" src="https://github.com/user-attachments/assets/028a93ac-4502-4ca8-917d-c66bc965503b" />

------------------------------------------------------------------------

# 5. Data Model (Firestore)

## users/{uid}

-   userId
-   email
-   phone
-   role: CUSTOMER \| ADMIN
-   preferredChannel: EMAIL \| SMS

## events/{eventId}

-   eventId
-   title
-   category
-   location
-   dateTime
-   status: ACTIVE \| CANCELLED
-   capacityTotal
-   capacityRemaining

## reservations/{reservationId}

-   reservationId
-   userId
-   eventId
-   quantity
-   status: ACTIVE \| CANCELLED
-   createdAt
-   confirmationChannel
-   confirmationStatus

------------------------------------------------------------------------

# 6. Core Invariants

-   Only ACTIVE events are visible to customers.
-   capacityRemaining \>= 0
-   Reservation creation decreases capacity atomically.
-   Cancellation restores capacity atomically.
-   Users can only access their own reservations.
-   Only admins can modify events.

------------------------------------------------------------------------

# 8. Key Use Cases

## UC-1 Register Account

1.  User enters email or phone.
2.  System validates input.
3.  Firebase Auth creates account.
4.  Firestore user document created.
5.  User authenticated.

## UC-2 View Active Events

1.  Query Firestore where status = ACTIVE.
2.  Display results.

## UC-3 Reserve Tickets

1.  Validate quantity.
2.  Execute Firestore transaction.
3.  On success → trigger confirmation.

## UC-4 Cancel Reservation

1.  Execute Firestore transaction.
2.  Restore capacity.

## UC-5 Admin Cancel Event

1.  Set status = CANCELLED.
2.  Notify affected users.

------------------------------------------------------------------------

# 9. Android Project Structure

    app/
      src/main/java/com/soen345/project/
        common/
        model/
        auth/
        users/
        events/
        reservations/
        admin/
        notifications/

------------------------------------------------------------------------

End of Document