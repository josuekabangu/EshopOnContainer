# Étape 1 : restauration et publication
# Image de Catalog.API, construite par GitHub Actions (.github/workflows/images.yml)
# Second test de la boucle : mesure de la durée du push au dernier service prêt
FROM mcr.microsoft.com/dotnet/sdk:10.0@sha256:1c547a334138af68cb39bc40ac7cb312d805818994691ac7bd4548340947a0fa AS build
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
FROM mcr.microsoft.com/dotnet/aspnet:10.0@sha256:a84a78a01d38f9fe54058562a507c0fc24f9193625a4d3df124755a985d14d72 AS final
WORKDIR /app

COPY --from=build /app/publish/ ./

ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080

# Exécution avec l'utilisateur non privilégié fourni par l'image de base
USER $APP_UID

ENTRYPOINT [ "dotnet", "Catalog.API.dll" ]
