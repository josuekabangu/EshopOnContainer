# Étape 1 : restauration et publication
# Image de Catalog.API, construite par GitHub Actions (.github/workflows/images.yml)
# Second test de la boucle : mesure de la durée du push au dernier service prêt
FROM mcr.microsoft.com/dotnet/sdk:10.0@sha256:aff8e56307cc2389d1b07d60a2d9512402361d445be6e24630e1edf89ae50bcd AS build
WORKDIR /src 

# Fichiers de configuration racine du dépôt .NET
COPY application/eShop/global.json ./
COPY application/eShop/Directory.Packages.props ./ 
COPY application/eShop/Directory.Build.props ./
COPY application/eShop/Directory.Build.targets ./
COPY application/eShop/nuget.config ./

# Sources et projets référencés 
COPY application/eShop/src/ ./src/ 

# Restauration des référencés 
RUN dotnet restore src/Catalog.API/Catalog.API.csproj

# Publication
RUN dotnet publish src/Catalog.API/Catalog.API.csproj \
    --configuration Release \
    --output /app/publish \
    --no-restore

# Étape 2 : Image d'exécution
FROM mcr.microsoft.com/dotnet/aspnet:10.0@sha256:e4f02c02f087efd118ac2d279306df7ef2c686945dd9e42e53a5666564830cd7 AS final
WORKDIR /app

COPY --from=build /app/publish/ ./

ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080

# Exécution avec l'utilisateur non privilégié fourni par l'image de base
USER $APP_UID

ENTRYPOINT [ "dotnet", "Catalog.API.dll" ]
