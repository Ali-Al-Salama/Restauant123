# Restaurant Management API

A backend REST API for a restaurant, built with **ASP.NET Core** and **Entity Framework Core**.

Customers can register, browse the menu, order meals, and pay. Managers can manage the meals, the weekly menu, the orders, the payments, and the users.

> **Note:** This is a learning project that I wrote a few years ago. It is a medium-size project and it has **no frontend** (backend only). Please read [Known limitations](#known-limitations) for an honest list of what I would change today.

![Overview](docs/restaurant-api-overview.png)

## Tech stack

- C# and ASP.NET Core Web API (.NET 8)
- Entity Framework Core (`AppDBContext`)
- Services with dependency injection
- Custom middleware for authentication, roles, and global exception handling
- Custom access token and refresh token

## Main parts

- **Controllers**: the API endpoints
- **Services**: the business logic (menu, orders, payments, users, tokens, password reset)
- **DTO**: request and response models
- **Persistence**: `AppDBContext` and the entities (`User`, `Item`, `WeeklyMenu`, `Order`, `Payment`, `pendingUser`, `ResetPassword`)
- **Middleware**: `auth` (token and role check) and `RestaurantException` (global error handler)
- **utils**: encryption, token settings, and helper classes

## Authentication

1. The user logs in and receives an **access token** (valid for hours) and a **refresh token** (valid for days).
2. The client sends the access token in the `accesstoken` request header.
3. The auth middleware decrypts the token, checks the expiry time, and loads the user.
4. Routes under `api/manager` need the `manager` role. For the other protected routes, the middleware passes the user id to the controller.
5. When the access token expires, the client calls `refresh-token` to get a new one.

Routes under `/api/user/` (login, refresh token, registration) do not need a token. All other routes need one. The password reset routes also need one.

## Endpoints

### Account (`/api/user`)

| Method | Route | Description |
|---|---|---|
| POST | `/api/user/Pending-register/create` | Start registration: create a verification code for an email |
| POST | `/api/user/Register/create` | Finish registration with the verification code |
| POST | `/api/user/login` | Log in, get access and refresh tokens |
| POST | `/api/user/refresh-token` | Get a new access token from a refresh token |
| POST | `/api/user/reset-password/send-confirm-code` | Send a reset code to the user's email |
| PUT | `/api/user/reset-password/verificate` | Set a new password with the code |

### Customer (token needed)

| Method | Route | Description |
|---|---|---|
| GET | `/api/restaurant/menu/get` | Available meals |
| GET | `/api/meal/get/{id}` | One meal |
| GET | `/api/weekly/get` | Weekly menu |
| POST | `/api/order/create` | Create an order |
| GET | `/api/order/get` | List orders |
| PUT | `/api/order/update` | Update an order |
| DELETE | `/api/order/delete/{id}` | Delete an order |
| POST | `/api/payment/create` | Create a payment for an order |
| GET | `/api/payment/get/{id}` | Get a payment |
| PUT | `/api/payment/update` | Update a payment |
| DELETE | `/api/payment/delete` | Delete a payment |

### Manager (token and `manager` role needed)

| Area | Routes |
|---|---|
| Meals | `api/manager/restaurant`: `get`, `get/{id}`, `create`, `update`, `delete/{id}` |
| Weekly menu | `api/manager/weekly`: `get`, `create`, `update`, `delete/{id}` |
| Orders | `api/manager/order`: `get`, `get/{userId}`, `create`, `update`, `delete/{id}` |
| Users | `api/manager/user`: `create`, `get-all`, `get/{id}`, `update`, `delete/{id}` |
| Payments | `api/payment/manager`: `create`, `get/{id}`, `update`, `delete` |

A meal cannot be deleted if there are orders for it.

## How to run

**Requirements:** .NET 8 SDK and a database supported by EF Core.

```bash
git clone <your-repo-url>
cd <repo-folder>

# 1. Set your connection string in appsettings.json (or use user-secrets)
# 2. Create the database
dotnet ef database update

# 3. Run
dotnet run
```

Then call the API with Postman or Swagger.

Example flow:
1. `POST /api/user/Pending-register/create` with an email
2. `POST /api/user/Register/create` with the user data and the verification code
3. `POST /api/user/login?email=...&password=...`
4. Send the returned access token in the `accesstoken` header for all other calls

> Do not commit real connection strings, keys, or passwords. Use `dotnet user-secrets` or environment variables.

## Known limitations

I wrote this project while I was learning, so I know it is not production-ready. If I rebuilt it now, I would:

- Use standard **JWT** and the ASP.NET Core authentication and authorization system instead of my own token format
- Check the **owner** of every order and payment, and protect the payment manager routes with the manager role
- Return DTOs instead of database entities, and never return password data
- Send the login data in the request body, not in the query string
- Hash the password in every flow, use a random reset code with an expiry time, and send the registration code by email
- Use `async/await` for all database calls
- Add input validation, tests, and logging

## Author

[Ali SALAMA] - [www.linkedin.com/in/ali-salama-b93871338]

Feedback is welcome. Please open an issue or send me a message.
