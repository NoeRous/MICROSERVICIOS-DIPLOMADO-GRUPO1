# Etapa 1: build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY . .
RUN dotnet restore ./PlanesAlimentacion.WebApi/PlanesAlimentacion.WebApi.csproj
RUN dotnet publish ./PlanesAlimentacion.WebApi/PlanesAlimentacion.WebApi.csproj -c Release -o /app/publish

# Etapa 2: runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .

EXPOSE 8080
ENTRYPOINT ["dotnet", "PlanesAlimentacion.WebApi.dll"]
