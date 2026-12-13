FROM mcr.microsoft.com/dotnet/sdk:8.0 AS builder
WORKDIR /app
COPY dotnet-api.csproj ./
RUN dotnet restore

COPY Program.cs ./
RUN dotnet publish -c Release -o /app/dist --no-restore /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=builder /app/dist .

EXPOSE 8080
CMD ["dotnet", "dotnet-api.dll"]