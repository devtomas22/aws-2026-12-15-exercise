# Förklaring

## Region

Region: eu-north-1

Motiverat av att de flesta kunder finns i denna region.

## Zonval

En dimensionering av subnät för 3 AZ görs på förhand, under antagandet att behovet kan uppstå om t.ex. 2 AZ ligger nere samtidigt — även om det är osannolikt.

Med hjälp av olika regler kring autoskalning kan man undvika att använda applikationsservrar i fler än 2 AZ i onödan, men om det behövs ska relevant nätverksuppsättning finnas på plats.

## Val av CIDR-block inom VPC:ets subnät

I AWS-dokumentationen (https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html#subnet-basics) listas fem olika typer av subnät:

- Publikt subnät
- Privat subnät
- VPN-only subnät
- Isolerat subnät
- EVS subnät

Här tog jag ett beslut att segmentera VPC:et 10.20.0.0/16 i åtta block (dock inte som riktiga subnät, utan som adressplanens delar per subnettyp):

- 10.20.0.0/20   Publika subnät
- 10.20.32.0/20  Privata subnät
- 10.20.64.0/20  Reserverat
- 10.20.96.0/20  Isolerade subnät
- 10.20.128.0/20 Reserverat
- 10.20.160.0/20 Reserverat
- 10.20.192.0/20 Reserverat
- 10.20.224.0/20 Reserverat

Och gällande de faktiska subnäten i AWS:

Publikt subnät eu-north-1 AZ1: 10.20.0.0/24
Publikt subnät eu-north-1 AZ2: 10.20.1.0/24
Publikt subnät eu-north-1 AZ3: 10.20.2.0/24

Privat subnät eu-north-1 AZ1: 10.20.32.0/24
Privat subnät eu-north-1 AZ2: 10.20.33.0/24
Privat subnät eu-north-1 AZ3: 10.20.34.0/24

Reserverat subnät eu-north-1 (Ledigt /24): 10.20.64.0/24

## Ledigt /24

Här valde jag att plocka det första lediga /24 ur den första teoretiskt reserverade delen — 10.20.96.0/20.

## Framtidssäkring

Min tanke här är att framtidssäkra användningsområdet genom att redan nu avsätta reserverade block (och det första reserverade subnätet, 10.20.64.0/24), så att nya typer av subnät senare kan läggas in utan att den befintliga adressplanen bryts.
