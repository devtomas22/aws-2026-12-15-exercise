# Förklaring

## Region

Region: eu-north-1

Motiverat av att de flesta kunder finns i denna region.

## Zonval

En dimensionering av subnät för 3 AZ görs på förhand, under antagandet att behovet kan uppstå om t.ex. 2 AZ ligger nere samtidigt — även om det är osannolikt.

Med hjälp av olika regler kring autoskalning kan man undvika att använda applikationsservrar i fler än 2 AZ i onödan, men om det behövs ska relevant nätverksuppsättning finnas på plats.

## Val av CIDR-block inom VPC:ets subnät

Publikt subnät eu-north-1 AZ1: 10.20.0.0/24
Publikt subnät eu-north-1 AZ2: 10.20.8.0/24
Publikt subnät eu-north-1 AZ3: 10.20.16.0/24

Privat subnät eu-north-1 AZ1: 10.20.32.0/24
Privat subnät eu-north-1 AZ2: 10.20.40.0/24
Privat subnät eu-north-1 AZ3: 10.20.48.0/24

Reserverat subnät eu-north-1 (Ledigt /24): 10.20.64.0/24

Min numreringskonvention bygger på att gruppera ihop samma typer och samma AZ bredvid varandra: t.ex. fördimensionerat att 10.20.0.0/24, 10.20.1.0/24, 10.20.2.0/24 osv. är till för publika subnät i AZ1 (rum att växa), och att en person som är familjär med konventionen mer eller mindre ska kunna räkna ut vilken typ och AZ ett subnät är tänkt för, bara baserat på adressen.

## Orderdata

Var läggs databasen för orderinformationen?

Precis som i föregående dag väljer jag att lägga detta i de privata subnäten.

Jag väljer att köra Aurora Serverless i ett privat subnät.

Enligt vad jag kollat upp körs den med en writer (ledare) och en reader (följare). Failover fungerar så att en reader-instans kan bli en writer-instans om en annan instans går ner.

Placering i separata AZ:er är med hänsyn till feltolerans (failover).

Placering i ett privat subnät är med hänsyn till nätverkssegmentering, d.v.s. att databasen inte behöver tillgång till internet eller vara åtkomlig direkt från det.

## Kvarstående risk

Den kvarstående risken är förmodligen att en hel region går ner samtidigt.

Utöver det vore det förmodligen bättre att köra en genuin serverless databas, en som inte har någon nedtid vid t.ex. failover.
