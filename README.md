# Event Registration API

ASP.NET Core Web API for event registration with email confirmation via **Mailtrap** (Sandbox SMTP). Manage events and registrations with business rules and Swagger/Postman support.

## Features

- **Event APIs:** Create, get all, get by ID, delete (blocked if registrations exist)
- **Registration APIs:** Register for event (sends confirmation email), get registration by ID, get registrations by event, cancel registration
- **Business rules:** Capacity limit, no duplicate email per event, no registration for past events, no delete event with registrations
- **Email:** Mailtrap Sandbox SMTP for confirmation emails (event name, date, location, registration ID)
- **Documentation:** Swagger UI, Postman import, [TESTING_GUIDE.md](TESTING_GUIDE.md) for step-by-step testing

## Tech Stack

- .NET 9, ASP.NET Core Web API  
- Entity Framework Core, SQL Server  
- Mailtrap (SMTP), Swashbuckle (Swagger)

## Prerequisites

- .NET 9 SDK  
- SQL Server (e.g. SSMS 2022)  
- Mailtrap account (Sandbox SMTP credentials)

## Setup

### 1. Database (SQL Server)

1. Open **SQL Server Management Studio** and connect to your server.
2. Create a database: **Databases** → **New Database** → name: `Mansi_EventRegistration` → **OK**.
3. The API applies migrations on startup and creates `Events` and `Registrations` tables.

### 2. Connection string

In **`EventManagement/EventManagement/appsettings.json`** and **`appsettings.Development.json`**, set the connection string for your server and database:

```json
"ConnectionStrings": {
  "DefaultConnection": "Data Source=YOUR_SERVER;Initial Catalog=Mansi_EventRegistration;User Id=YOUR_USER;Password=YOUR_PASSWORD;TrustServerCertificate=True"
}
```

### 3. Mailtrap (Sandbox SMTP)

1. In [Mailtrap](https://mailtrap.io): **Sandboxes** → **My Sandbox** → **Integration** → **SMTP**.
2. Copy **Host**, **Port**, **Username**, **Password**.
3. In **`EventManagement/EventManagement/appsettings.Development.json`**:

```json
"Mailtrap": {
  "Host": "sandbox.smtp.mailtrap.io",
  "Port": 587,
  "Username": "YOUR_SMTP_USERNAME",
  "Password": "YOUR_SMTP_PASSWORD",
  "SenderEmail": "noreply@eventregistration.local",
  "SenderName": "Event Registration"
}
```

Do not commit real credentials; use User Secrets or environment variables in production.

### 4. Run the API

```bash
cd EventManagement/EventManagement
dotnet restore
dotnet run
```

Or run from Visual Studio (F5). Swagger opens at **http://localhost:5229/swagger** (or the port shown in the console).

## API Summary

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/events` | Create event |
| GET | `/api/events` | Get all events |
| GET | `/api/events/{id}` | Get event by ID |
| DELETE | `/api/events/{id}` | Delete event (fails if registrations exist) |
| POST | `/api/events/{eventId}/registrations` | Register for event (sends email) |
| GET | `/api/registrations/{registrationId}` | Get registration by ID |
| GET | `/api/events/{eventId}/registrations` | Get registrations for event |
| DELETE | `/api/registrations/{registrationId}` | Cancel registration |

## Testing

For **step-by-step scenarios**, Mailtrap setup, business-rule checks, and copy-paste request bodies, see **[TESTING_GUIDE.md](TESTING_GUIDE.md)**.

**Postman:** Import → Link → `http://localhost:5229/swagger/v1/swagger.json` (use your running API port).

## License

MIT
