# Förklaring

## Region

Region: eu-north-1

## Zonval

## Val av CIDR-block inom VPC:ets subnät

Publikt subnät eu-north-1 AZ1: 10.20.0.0/24
Publikt subnät eu-north-1 AZ2: 10.20.8.0/24

Privat subnät eu-north-1 AZ1: 10.20.32.0/24
Privat subnät eu-north-1 AZ2: 10.20.40.0/24

Reserverat subnät eu-north-1 (Ledigt /24): 10.20.64.0/24

Min numreringskonvention bygger på att gruppera ihop samma typer och samma AZ bredvid varandra: t.ex. fördimensionerat att 10.20.0.0/24, 10.20.1.0/24 är till för publika subnät i AZ1 (rum att växa).

## Orderdata

Var läggs databasen för orderinformationen?

EC2 och RDS ligger i samma privata subnät för att undvika exponering mot Internet.

## Kvarstående risk

Den kvarstående risken är att den tredje AZ:n inte används eller är dimensionerad för.

Utöver det vore det förmodligen bättre att köra en genuin serverless databas (exempelvis DynamoDB), en som inte har samma typ av nedtid vid t.ex failover som en RDS kan ha.
