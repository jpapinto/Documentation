# UML Class Diagram for Nikola EV Services (NikEV)

## Overview

This document outlines the preliminary UML class diagram for the Nikola EV Services (NikEV) platform. The platform aims to provide a unified digital solution for EV drivers to search, book, charge, and pay for charging services across diverse charging networks, and for station operators to manage their charging stations.

## Core Classes

### User

Represents a user of the system. This is an abstract class with two concrete subclasses: `EvDriver` and `StationOperator`.

-   **Attributes:**
    -   `userId`: Unique identifier for the user.
    -   `name`: User's name.
    -   `email`: User's email address.
    -   `password`: User's password. (hash?)
-   **Responsibilities:**
    -   Authentication and authorization.

### EvDriver

Represents an electric vehicle driver.

-   **Attributes:**
    -   `vehiclePlate`: Vehicle plate number (unique)
    -   `paymentMethod`: Payment information. -> pay per use or subscription?
-   **Responsibilities:**
    -   Search for charging stations.
    -   Book charging slots.
    -   Initiate and terminate charging sessions.
    -   Make payments.
    -   View charging history.

### StationOperator -> **should it be like an admin for every station or a single station operator?**

Represents a charging station operator.

-   **Attributes:**
    -   `stationId`: Identifier for the charging station managed by the operator.
-   **Responsibilities:**
    -   Manage charging station availability and maintenance.
    -   Monitor daily operations.
    -   Configure charging slots and pricing. (configure off-peak charging slots and discounts)
    (-   View consumption reports.)

### ChargingStation

Represents a charging station.

-   **Attributes:**
    -   `stationId`: Unique identifier for the charging station.
    -   `location`: Location of the station (e.g., coordinates, address).
    -   `availability`: Current availability of the station.
    -   `costPerKWh`: Cost per kWh of charging. **(every slot has the same cost?)**
    -   `operator`: Station operator. ??? -> depends on the decision made above
-   **Responsibilities:**
    -   Provide information about its location and availability.
    -   Manage charging slots.

### ChargingSlot

Represents a time slot for charging at a specific station.

-   **Attributes:**
    -   `slotId`: Unique identifier for the slot.
    -   `station`: Charging station.
    -   `startTime`: Start time of the slot. **(shouldnt this be at charging station level?)**
    -   `endTime`: End time of the slot.     **(shouldnt this be at charging station level?)**
    -   `isLocked`: Indicates if the slot is locked. **(for me, unlock is literally unplugging the charger cable from the slot and plugging it to the car)**
    -   `isBooked`: Indicates if the slot is booked.
-   **Responsibilities:**
    -   Manage booking status.
    -   Store time information.

### Booking

Represents a booking made by an EV driver for a charging slot.

-   **Attributes:**
    -   `bookingId`: Unique identifier for the booking.
    -   `driver`: EV driver who made the booking.
    -   `slot`: Charging slot booked.
    -   `bookingTime`: Time of booking.
    -   `status`: Booking status (e.g., booked, cancelled, completed).
-   **Responsibilities:**
    -   Record booking details.
    -   Manage booking lifecycle.

### ChargingSession

Represents a charging session.

-   **Attributes:**
    -   `sessionId`: Unique identifier for the charging session.
    -   `booking`: Associated booking (if applicable).
    -   `startTime`: Session start time.
    -   `endTime`: Session end time.
    -   `energyConsumed`: Energy consumed during the session.
    -   `cost`: Total cost of the session. **(stationCost*(energyConsumed/Kw))**
-   **Responsibilities:**
    -   Track charging session details.
    -   Calculate charging cost.

### Payment

Represents a payment transaction.

-   **Attributes:**
    -   `paymentId`: Unique identifier for the payment.
    -   `driver`: EV driver making the payment.
    -   `session`: Associated charging session.
    -   `amount`: Payment amount.
    -   `paymentTime`: Time of payment.
    -   `status`: Payment status.
-   **Responsibilities:**
    -   Process payment transactions.
    -   Record payment details.

## Relationships

-   `EvDriver` is a subclass of `User`.
-   `StationOperator` is a subclass of `User`.

-   `ChargingStation` is managed by a `StationOperator`. *(Association)*
-   `ChargingStation` has many `ChargingSlot`s. *(Composition: A `ChargingSlot` cannot exist without its parent `ChargingStation`, and if a `ChargingStation` is deleted, all its `ChargingSlot`s are also deleted.)*
-   `EvDriver` creates a `Booking` for a `ChargingSlot`. *(Association: One `EvDriver` can create many `Booking`s, but each `Booking` is associated with one `EvDriver`.)*
-   A `ChargingSession` is associated with a `Booking` (or can be ad-hoc). *(Association: One `ChargingSession` can be linked to one `Booking`, but a `ChargingSession` can also exist without a `Booking`.)* 
-   A `Booking` has a `Payment`. *(Association: One `Booking` can have one `Payment`, and one `Payment` is linked to one `Booking`.)*

## Notes

-   Consider adding classes for:
    -   **Map/Geolocation Services:** To handle location-based operations.
    -   **Notifications:** To manage notifications to users.
    -   **CO2Footprint:** To calculate and display CO2 savings. 
-   The relationships between classes can be further defined with multiplicities and navigability.
-   This diagram focuses on the core domain entities and does not include UI or persistence details.
