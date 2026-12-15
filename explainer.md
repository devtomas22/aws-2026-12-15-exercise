# Region (explainer)

## Region: eu-north-1

Motiverat av att de flesta finns i den regionen.

## English note

- Region target: **eu-north-1** (Stockholm).
- Rationale (Swedish, as above): *"Motiverat av att de flesta finns i den
  regionen"* — chosen because most things/users live in that region (lowest
  latency, data locality under GDPR/Schrems II, pricing in EUR).
- Subnet plan in this region: public = 10.20.{0..2}.0/24 in eu-north-1a/b/c,
  private = 10.20.{32..34}.0/24 in eu-north-1a/b/c.
- Separat konstaterande för sandbox-kontot i AWS Organizations (org
  674998908974): dess SCP nekar flera EC2-/CFN-anrop i eu-north-1 (t.ex.
  ec2:DescribeAvailabilityZones, cloudformation:ListStacks) medan samma
  anrop fungerar i us-east-1. Därför är den här mallen en fristående
  övningsartefakt, inte kopplad till det kontot ("ignoring aws"). Ingen
  deployment har skett.
