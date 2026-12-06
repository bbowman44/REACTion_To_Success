# REACTion_To_Success

A playground for front-end frameworks, all talking to **one backend API**. The backend, *Twisted Relay*, is an aggregator. It pulls data from outside sources (Battle.net to start), so my own apps and bots get one consistent API whose output I control. Several front ends (Angular, React, plain HTML/JS) sit on top so I can try each framework against the same data.

## What's in here

| Folder | What it is | Stack |
|--------|-----------|-------|
| [`.NET_10/Twisted_Relay`](.NET_10/Twisted_Relay) | The aggregator API | ASP.NET Core (.NET 10), EF Core + SQL Server, OpenAPI/Swagger |
| [`AngularWebApp`](AngularWebApp) | Main front end: home, endpoints and login pages, header/footer, image carousel, todos | Angular 21, SCSS, Vitest |
| [`ReactWebApp`](ReactWebApp) | React front end (fresh Vite template) | React 19, TypeScript, Vite |
| [`Non-AngularWebApp`](Non-AngularWebApp) | No-framework baseline with a light/dark theme toggle | HTML, CSS, vanilla JS, Bootstrap |

## Twisted Relay (the API)

Split into layers so each part has one job:

```
Twisted_Relay/
├── API/                   # controllers, [ApiKey] attribute, Program.cs, DI setup
├── Domain/                # entities, DTOs, models, interfaces, services
├── Twisted.UseCases/      # handlers (Battle.net calls, encryption experiments)
└── Twisted.Infrastructure # EF Core DbContext + migrations, external API clients, repositories
```

### Endpoints

| Method | Route | What it does |
|--------|-------|--------------|
| GET | `/BnetAPI/TokenPrice` | Gets a Battle.net OAuth2 token, then returns the current WoW Token price |
| GET | `/Test/SymmetricEncrypt` | AES encryption demo |
| GET | `/Test/AsymmetricEncrypt` | RSA encryption demo |
| GET | `/Test/Hashing` | Password-hashing demo |

Every endpoint requires the `Twisted-Key` header. The `[ApiKey]` attribute compares it, in constant time, with the `ApiKey` stored in user secrets, and returns `401` if it doesn't match. It's a lightweight lock until real users and logins exist, so things like the [Discord bot](https://github.com/bbowman44/Jibolba-Bot) can call the API safely.

### Running the API

Requirements: .NET 10 SDK and a local SQL Server.

```powershell
cd .NET_10/Twisted_Relay/API
dotnet user-secrets set "ConnectionStrings:TwistedDB" "<your connection string>"
dotnet user-secrets set "BnetCredentials:BnetClientId" "<client id>"
dotnet user-secrets set "BnetCredentials:BnetClientSecret" "<client secret>"
dotnet user-secrets set "ApiKey" "<random base64 key>"
dotnet run
```

On startup the app applies any pending EF Core migrations. In Development, Swagger UI is at `/swagger`; paste the API key into **Authorize** once and it's sent with every request.

More notes (user secrets, migrations, AES/RSA, hashing) live in [`API/DevelopmentNotes.md`](.NET_10/Twisted_Relay/API/DevelopmentNotes.md).

## Running the front ends

```powershell
# Angular
cd AngularWebApp; npm install; npm start        # http://localhost:4200

# React
cd ReactWebApp; npm install; npm run dev        # http://localhost:5173

# Plain HTML/JS
# open Non-AngularWebApp/index.html in a browser
```

## Next up

- [ ] More Battle.net / WoW endpoints (built on the per-game repository split)
- [ ] Move the Blizzard base URL into `appsettings.json`
- [ ] Format the token price as gold (drop the silver/copper)
- [ ] Wire the Angular **Endpoints** page to the API
- [ ] Build out the React app beyond the template
- [ ] More sources beyond Battle.net (Steam is next; the key is already in user secrets)
