## <file>
## <summary>
## Dockerfile for Hawk.Web (Razor Pages app).
## Builds and publishes the app; database migrations are applied on startup by IdentitySeeder.
## Runs as the non-root .NET user ($APP_UID, 1654). Writable paths: /tmp, /app/logs (file logging),
## and /var/lib/hawk (DataProtection keys). Works with a read-only root filesystem when
## Hawk__Logging__File__Enabled=false and the keys path is a mounted volume.
## </summary>
## </file>

FROM node:20-alpine AS assets
WORKDIR /src/Hawk.Web

COPY Hawk.Web/package.json Hawk.Web/package-lock.json ./
RUN npm ci

COPY Hawk.Web/Assets ./Assets
COPY Hawk.Web/tailwind.config.js ./tailwind.config.js
COPY Hawk.Web/Pages ./Pages
COPY Hawk.Web/Areas ./Areas
COPY Hawk.Web/Services ./Services
COPY Hawk.Web/Data ./Data
RUN mkdir -p ./wwwroot/css
RUN npm run build:css

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

COPY Hawk.Web/Hawk.Web.csproj Hawk.Web/
RUN dotnet restore Hawk.Web/Hawk.Web.csproj

COPY . .
COPY --from=assets /src/Hawk.Web/wwwroot/css/app.css Hawk.Web/wwwroot/css/app.css
RUN dotnet publish Hawk.Web/Hawk.Web.csproj -c Release -o /app/publish

# Pinned to an exact runtime patch: a cached floating `aspnet:10.0` tag kept shipping 10.0.10 (Critical CVEs).
# Bump this on every .NET patch Tuesday and build with `docker build --pull`.
FROM mcr.microsoft.com/dotnet/aspnet:10.0.16 AS final
WORKDIR /app
# Bind explicitly to IPv4 in containers to keep inter-container connectivity predictable.
ENV ASPNETCORE_URLS=http://0.0.0.0:8080
EXPOSE 8080

COPY --from=build /app/publish .

# Writable directories for the non-root user:
# - /app/logs: Serilog file sink (volume mounted in docker-compose).
# - /var/lib/hawk/dpkeys: default DataProtection keys path in containers.
# - /var/lib/hawk/keys: keys path used by the DualConsult app-server template (Hawk__DataProtection__KeysPath).
# Fresh named volumes inherit this ownership. Volumes/host paths created by older (root) images must be chowned to 1654.
RUN mkdir -p /app/logs /var/lib/hawk/dpkeys /var/lib/hawk/keys \
    && chown -R $APP_UID:$APP_UID /app/logs /var/lib/hawk

USER $APP_UID

ENTRYPOINT ["dotnet", "Hawk.Web.dll"]
