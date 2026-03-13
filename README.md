# Entornos-7.5

# Fase 1: Análisis de Requisitos (Criterios a, b)

```mermaid
flowchart TD
    actor1["Member"]
    actor2["Administrator"]
    
    UC_Login["Login"]
    UC_Book["Book Collective Class"]
    UC_Waitlist["Join Waitlist"]
    UC_Create["Manage Classes"]
    UC_Cancel["Cancel Session"]
    
    actor1 --> UC_Book
    actor1 --> UC_Login
    actor2 --> UC_Login
    actor2 --> UC_Create
    actor2 --> UC_Cancel
    
    UC_Book -.->|include| UC_Login
    UC_Waitlist -.->|extend| UC_Book

```

#Fase 2: Diseño de la Interacción

```mermaid

%% Diagrama de Secuencia para el proceso "Confirmar Reserva"
%% Objetos: :Member, :WebUI, :BookingManager, :Database

sequenceDiagram
    participant Member as ":Member"
    participant WebUI as ":WebUI"
    participant BookingManager as ":BookingManager"
    participant Database as ":Database"

    %% El socio pulsa el botón "Confirmar Reserva"
    Member->>WebUI: clickConfirmReservation()
    %% La interfaz envía la petición al gestor de reservas
    WebUI->>BookingManager: confirmReservationRequest()
    %% El gestor consulta la disponibilidad en la base de datos
    BookingManager->>Database: checkAvailability()
    Database-->>BookingManager: availabilityResult()

    alt seatsAvailable
        %% Si hay aforo, se guarda la reserva
        BookingManager->>Database: saveBooking()
        Database-->>BookingManager: bookingSaved()
        %% Se confirma la reserva al socio
        BookingManager->>WebUI: showSuccess()
        WebUI-->>Member: displaySuccessMessage()
    else noSeatsAvailable
        %% Si no hay aforo, se informa al socio (podría ofrecer lista de espera)
        BookingManager->>WebUI: showNoSeatsOrWaitingList()
        WebUI-->>Member: displayNoSeatsMessage()
    end
```
#

```mermaid

graph TD
    M((:Member)) -- "1: clickConfirmBooking()" --> UI[:WebInterface]
    UI -- "2: validateAndReserve()" --> BM[:BookingManager]
    BM -- "3: checkAvailability() / 4: saveBooking()" --> DB[(:Database)]
    BM -. "5: bookingConfirmed" .-> UI

```

# Fase 3: Lógica del Proceso

```mermaid

stateDiagram-v2
    [*] --> ReceiveRequest: Recibir solicitud
    
    state "Check Fee Status" as CheckPayment
    ReceiveRequest --> CheckPayment
    
    state payment_choice <<choice>>
    CheckPayment --> payment_choice
    
    payment_choice --> CheckCapacity: [isPaid == true]
    payment_choice --> RejectBooking: [isPaid == false]
    
    state "Check Class Capacity" as CheckCapacity
    state capacity_choice <<choice>>
    CheckCapacity --> capacity_choice
    
    capacity_choice --> BlockSpot: [hasCapacity == true]
    capacity_choice --> RejectBooking: [hasCapacity == false]
    
    BlockSpot --> SendConfirmation: Enviar email de confirmación
    SendConfirmation --> [*]
    
    RejectBooking --> [*]: Notificar error al Socio

```

# Fase 4: Ciclo de Vida del Objeto

```mermaid

stateDiagram-v2
    [*] --> Pending: requestBooking()
    
    Pending --> Confirmed: confirm()
    Pending --> Cancelled: cancel()
    
    Confirmed --> Attended: makeCheckIn()
    Confirmed --> NoShow: sessionEnded() [if no check-in]
    Confirmed --> Cancelled: cancel()
    
    Attended --> [*]
    NoShow --> [*]
    Cancelled --> [*]

```
