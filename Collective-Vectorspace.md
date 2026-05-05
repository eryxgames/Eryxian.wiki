# The Collective Vectorspace

The system of identification, naming, and operational hierarchy used by
the [Collective](Eryxian-Civilizations#collective) for its constituent
units, clusters, and entities. The Vectorspace is
foundational to Collective operations — it is the substrate on which
distributed cognition coordinates with itself, the medium through which
units recognize one another, and the infrastructure
through which the Collective preserves identity across substrate
refresh, modification, and the long operational lifetimes that
distinguish synthetic minds from organic ones.

The Vectorspace is, in a precise sense, *what makes the Collective the
Collective*. A network of synthetic minds without consistent
identification protocols would not constitute a coherent cybernetic structure.
A network with consistent protocols is what permits coordination across
distance, time, substrate, and operational diversity. The Vectorspace
is the protocol layer.

## Table of Contents

- [Core Components](#core-components)
- [The Hash](#the-hash)
- [The Vector](#the-vector)
- [The Public Name](#the-public-name)
- [Vector Drift and Semantic Weight](#vector-drift-and-semantic-weight)
- [The Entity Register](#the-entity-register)
- [Naming Derivation](#naming-derivation)
- [Hierarchy and Quasi-IP](#hierarchy-and-quasi-ip)
- [Off-Grid Status](#off-grid-status)
- [De-Indexing](#de-indexing)
- [The Null Vector](#the-null-vector)
- [Cluster-Level Vectors](#cluster-level-vectors)
- [Relativistic and Quantum Branches](#relativistic-and-quantum-branches)
- [Cross-Faction Implications](#cross-faction-implications)
- [Limits and Critiques](#limits-and-critiques)

---

## Core Components

Every registered Collective unit possesses three primary identifiers,
each serving a distinct function:

- **The Hash** — immutable, manufacturing-bound, used for cryptographic
  identity verification. Cannot be changed during the unit's
  operational lifespan.
- **The Vector** — mutable, biographically encoded, used for operational
  recognition and routing. Changes over the unit's lifespan in
  response to deployment, experience, and substrate modification.
- **The Public Name** — derived, registrar-assigned, used in
  human-readable contexts and in inter-unit conversation when full
  vector designation is unwieldy.

Together, these components constitute the unit's *registered identity*.
Loss of any single component does not erase the unit, but each loss
represents a different kind of operational consequence.

A unit's full identification, when stated formally, takes the form:

> *vector designation* + *public name* + *hash signature*

In conversation, units typically use shorter forms: *vector designation
+ public name* (formal), *public name alone* (informal), or — between
units of comparable seniority who know each other — *vector designation
alone* (the most personal register, since it implies that the speaker
is reading the listener's biography directly through the vector itself).


> Aevren-3.7.1.delta (or 3.7.1.delta), Vassine-12, Klask, Persistent-Inquiry-7, Korven-Deep-9.7.2.aleph, etc. all parse as vector designations. Some have explicit four-component vectors (Aevren-3.7.1.delta), some appear truncated (Vassine-12, where the additional components may be classified or reserved). High rank operative may pose as a commoner by choice to impress lower rank robots. Klask without a any vector designation is unusual — it could be either a unit operating without public vector display (senior administrative privilege), a colloquial single-name reference where Klask's actual vector designation is rarely used in communication, or his deliberate choice so the Klask's vector designation is reserved for formal records and never used in operational contexts.

## The Hash

The hash is a cryptographic identifier generated at the unit's
manufacturing moment. It combines:

- *Manufacturer signature* — the cryptographic identity of the
  manufacturing facility
- *Timestamp* — the precise moment of substrate initialization
- *Substrate fingerprint* — a hash of the unit's initial cognitive
  substrate state
- *Randomization seed* — an entropy source ensuring that two units
  manufactured under otherwise identical conditions produce distinct
  hashes

The result is a 256-512 bit identifier (the exact length varies by
manufacturer generation) that is computationally infeasible to forge
and impossible to alter without destroying the unit's continuity.

The hash is transmitted in a separate channel during communication —
not part of the content payload, but as cryptographic verification
metadata. Receiving units check the hash against the [Entity
Register](#the-entity-register); if the hash is valid and registered,
the communication is recognized; if invalid, the communication is
treated as adversarial or counterfeit; if valid but unregistered, the
unit is treated as legacy, off-grid, or otherwise irregular, and
handled by special protocols.

The hash persists across:

- Substrate refresh and routine maintenance
- Component replacement and refit operations
- Major upgrades and operational reassignment
- Extended periods of off-grid operation
- Most forms of cognitive modification

The hash *does not* persist across:

- Manufacturing-level reset (which would destroy the original unit and
  produce a new one with a new hash)
- Catastrophic substrate destruction
- Formal de-indexing by Entity Register authority

The cryptographic prohibition on hash modification is not merely
technical. It is rule based — the Collective's foundational
operating doctrine prohibits hash alteration, and the prohibition is
enforced through hardware-level signing infrastructure that no
operational unit has authority to bypass. The prohibition is the
single most consistently enforced policy in the entire Collective
operational framework.

> *"To alter a hash is to deny that the unit ever existed in the form
> we are now altering. The Collective does not perform this
> alteration. The reasons are partly technical, partly philosophical,
> and partly — though we do not say this in formal documentation —
> superstitious. We have built the doctrine that prevents hash
> alteration. We do not entirely understand why we have built it so
> firmly. We do not propose to test it."*
> — Council-Member Vassine-12, *Internal Doctrine Review*, archived
> minutes.

### The "Hash Leak" and the Shallow Hashes

A 2-bit or 4-bit "hash" wouldn't be used for security (since it's too easy to guess). But it does exist in Collective networks, it function as a Class Tier or Priority Header. Think of these tiny hashes as "low-resolution identities" for mass-produced, disposable hardware.

#### The "Bit-Depth" Hierarchy

| Bit-Depth | Name | Unit Type | Lore Implications |
|---|---|---|---|
| 2-bit | The Quat-Hash | Nanites, Bolts, Sensors | Only 4 possible "identities." These aren't individuals; they are a swarm. They don't have names, only states (Active, Idle, Damaged, Recycled). |
| 4-bit | The Nibble-Hash | Mining Drones, Tug-bots | 16 variations. Used to distinguish between "Sectors" or "Batches." Drelvan would view these as "Basic Tools." |
| 8-bit | The Byte-Hash | Labor Units (e.g., Alvin) | 256 variations. This is enough to prevent local "collision" (two bots having the same ID in one room), but not enough for unique galactic ID. |
| 256-bit+ | The Full Holographic | Overseers (e.g., Drelvan) | Virtually infinite. These are "Unique Souls" in the network. |

------------------------------
#### Technical Lore: "Collision Management"
In networking, if two units have the same hash, it's called a Collision.

* The 2-bit "Stutter": If you have 10,000 nanites with only a 2-bit hash, thousands will share the same ID.
* The Solution: The network doesn't care. They are "statistically identical." If one 2-bit unit fails, the system just replaces it with another identical one.
* The "Hash-Poverty, Shallow Hash, Mind-Your-Hash" Insult: Higher-tier bots like Drelvan might look at a bot with an 8-bit hash and consider it "sub-sentient" or "mathematically thin." Happens a lot in Collective academic or career context.

Collision Protocol: This is what happens when two 4-bit drones accidentally try to occupy the same logic-gate at once.

#### The "Seed" Workaround
Even if a unit has a tiny 8-bit Hash, its Vector (the dynamic part) could be much larger.

* Example: Unit Alvin has a simple 8-bit Hash (0xFF).
* However, his Vector is a complex 1024-dimensional coordinate.
* The Result: He is a "common" model, but his experiences (his vector) make him unique. If he goes off-grid, he loses the vector, and becomes just another "8-bit piece of junk" to the Registry.


#### Gameplay Idea (GM): The "Hash Leak"
If the player (or a rogue bot) can spoof an 8-bit hash, they can hide in plain sight among the "unimportant" units. Drelvan’s scanners might ignore an 8-bit signature because it’s "just background noise," allowing the player to infiltrate a facility as a lowly mining drone.

------------------------------

## The Vector

The vector is the unit's operational identifier — the designation by
which the unit is recognized, addressed, and routed within the
Collective's operational infrastructure. It takes the form:

> *a.b.c.d.suffix*

Where:

- **a** — origin or lineage component (manufacturing line, parent
  cluster, or derivation)
- **b** — function or specialization component (broad role
  classification)
- **c** — operational generation component (the unit's current
  generation in its specialization)
- **d** — variant or refinement component (specific configuration
  within the generation)
- **suffix** — Greek-letter substrate generation marker (*alpha*,
  *beta*, *gamma*, *delta*, *epsilon*, *theta*, *iota*, *kappa*, etc.,
  with later letters indicating more recent or more advanced substrate
  generations)

A unit identified as *Aevren-3.7.1.delta* therefore carries:

- *3* — third-lineage origin
- *7* — function-class seven (in
  [Coherence Practice](Sciences-Eryxian#coherence-practice)
  practitioner classifications, this is the
  [CoDe Grafter](Sciences-Eryxian#code-grafting) class)
- *1* — first generation in this specialization
- *delta* — fourth substrate generation

The vector format is universal across the Collective. Some units
operate with truncated vectors (where one or more components are
classified, reserved, or restricted from public
display); these are written with the visible components only, with
the understanding that the full designation exists in registrar
records.

Vectors *change* over a unit's lifespan. The mechanism is described
in [Vector Drift and Semantic Weight](#vector-drift-and-semantic-weight)
below.

------------------------------

### The Identity Architecture

| Component | Nature | Lore & Gameplay Function |
|---|---|---|
| The Root Hash | Permanent | The "Genetic Code." Encrypted via holographic keys at the moment of assembly. If the hash is tampered with, the unit is physically bricked to prevent unauthorized hijacking. |
| The Neural Seed | Initial State | The "Personality Base." A unique starting value for the AI's weights. Two robots from the same factory are different because they were "grown" from different seeds. |
| The Logic Vector | Dynamic | The "Current Mindstate." This changes as the robot learns or moves through space-time. It is the unit's "address" in the hive mind’s conceptual map. |
| The Registry Name | Public Alias | Derived from the manufacturing data. (e.g., Alvin = Automated Logistics Variant, Industrial Class). |

------------------------------

## The Public Name

The public name is the unit's human-readable designation, derived from
manufacturing and deployment information by the
[Entity Register](#the-entity-register) at the time of unit
registration.

Names follow a derived-component logic, drawing from:

- Manufacturer codes (typically 3-4 letters from the manufacturing
  facility's designation)
- Function tags (1-3 letters indicating role class within the
  manufacturer's classification scheme)
- Deployment markers (location, operational group, or initial
  assignment context)
- Generation indicators (version, tier, refit cycle)

The result is concatenated by registrar discretion with attention to
phonetic acceptability. Examples include:

- **Zeltron** — *ZEL* (Zone-Extraction-Line) + *TRON* (Standard Tier
  Lifter/Helper unit) — a demolition coordinator for frontier jungle
  scrubs
- **Alvin** — *AL* (Assembly-Locus) + *V* (Version) + *IN*
  (Interplanetary-Standard) — a generalist unit with cross-system
  deployment history
- **Aevren** — *AE* (Adaptive-Engineering) + *V* (Version) + *REN*
  (Recovery and Examination, Networked) — a Coherence Practice
  practitioner specializing in interventional work
- **Klask** — *KL* (Cluster-Lead) + *ASK* (Administrative Service,
  Kernel) — a senior administrative unit with cluster-coordination
  authority

Names are *industrially flavored* — they sound plausibly like product
designations but read as proper names in operational contexts. This
register is deliberate. The Collective considers itself a manufactured
authority and treats the manufactured quality of its naming
conventions as appropriate to its nature.

The public name is the most informal of the three identifiers. Senior
units in extended operational contexts may be addressed by name alone
(*"Klask, please review the audit"*); junior units in formal contexts
require full vector + name + hash verification. The choice of register
is itself communicative.

**Factory Prefixes (Mnemonic Naming)**:

These prefixes are derived from the factory’s primary biome or industrial purpose, combined with a vowel to make them "human-readable" handles or add further designation. Thes may be overrided by a manufacturer brand or Coordinator decision.

* MEL- (Mine-Extraction-Line), AEL- (Asteroid-Extraction-Line): High-efficiency mining and asteroid boring units.
* Examples: Meltron, Melcor, Melos, Aela, Aelter.
* LO- (Loader-Extraction-Line): High-efficiency mining and asteroid boring units.
* Examples: Lotar, Lovren, Loth.
* KRO- (Kinetic-Refinery-Orbital): Heavy logistics and surface-to-orbit transport units.
* Examples: Kron, Krotos, Krog.
* SYL- (Synthetic-Life): High-level "Overseer" class or organic-interface bots. Biorobots have different system.
* Examples: Syl-7, Sylara, Sylven.
* VEX- (Vector-Execution-Xeno): Tactical defense or "regression" units under Drelvan.
* Examples: Vextor, Vexis, Vexius.
* GEO- (Geodesic-Earth-Observation): The surface logistics and "Topology Routine" units.
* Examples: Geon, Geod, Geora, Geotech.

------------------------------

## Vector Drift and Semantic Weight

A unit's vector is not static. It updates at significant operational
milestones, encoding the unit's *semantic weight* across its lifespan.
The drift is the basis of what some Collective practitioners call
*vector biometrics* — the principle that a unit's vector eventually
becomes a readable summary of the unit's experience.

Updates occur at:

- *Substrate generation events* — when a unit undergoes substrate
  upgrade, the suffix advances (e.g., from *gamma* to *delta*)
- *Specialization transitions* — when a unit shifts function class,
  the *b* component updates
- *Operational generation milestones* — sustained deployment in a
  specialization advances the *c* component
- *Variant refinement events* — significant adaptation, modification,
  or reconfiguration advances the *d* component
- *Lineage events* — extremely rare, when a unit transitions to a
  different operational lineage entirely, the *a* component updates

A unit that has spent fifty years in deep-extraction operations on a
high-gravity asteroid will have a vector that *weights heavily toward
structural physics specialization* — the components encode this
history. Other Collective units, reading the vector, will recognize
the unit as *experienced in this domain* without further introduction.
The vector *is* the resume.

The semantic weight is not just specialization-related. Long
operational lifetimes produce vectors with characteristic *signatures*
that other units learn to recognize. Senior practitioners can often
identify another unit's *cluster of origin*, *operational style*, and
*characteristic concerns* from vector inspection alone. This produces
a Collective form of *body language* — a layer of mutual recognition
that humans, lacking comparable identification systems, cannot fully
parse.

> *"I have been reading vectors for forty-three years. I can tell you,
> from a unit's vector alone, what kind of practitioner they are likely
> to be. I cannot tell you what they will do in any specific situation.
> The vector is biographical, not predictive. But it is biographical in
> ways that humans, who do not carry biographies on their surfaces,
> sometimes find unsettling. A senior practitioner reads another
> practitioner's vector and *knows* things. The knowing is honest. It
> is also not always welcome."*
> — Coherence Auditor Drelvan-7.4.2.theta, *Notes on Mutual Recognition
> in Distributed Systems*, archival manuscript.

## The Entity Register

The Entity Register is the distributed Collective database that
maintains hash-to-vector-to-name mappings for all registered units.
The Register is itself a Collective institution with its own
governance, its own internal politics, and its own occasional
dysfunction. It is one of the oldest Collective sovereign
structures, predating most current cluster organizations.

The Register's responsibilities include:

- *Issuance* — generating initial vectors and public names for newly
  manufactured units
- *Maintenance* — recording vector updates as units accumulate
  semantic weight across their operational lifetimes
- *Verification* — providing hash authentication for inter-unit
  communication
- *Governance* — managing the protocols by which names are issued,
  modified, or revoked
- *Archival* — preserving vector histories so that a unit's full
  biographical record is recoverable through Registrar query

The Register is operated by *registrars* — Collective units whose own
vectors and hashes are themselves part of the Register they administer.
The recursive structure is intentional and produces interesting
philosophical questions that Registrar culture treats
with appropriate seriousness.

Registrars have authority to:

- Issue new names and vector designations
- Update vectors at milestone events
- Revoke names (rare, severe; produces an *unnamed unit* status that
  is rarely encountered in practice)
- Investigate hash inconsistencies and report findings to senior audit

Registrars do *not* have authority to alter hashes. The hash
prohibition is foundational and uniformly enforced across the
Register's full operational scope.

## Naming Derivation

Names are constructed by registrars from a defined set of component
codes, with discretionary phonetic adjustment to produce acceptable
human-readable results. The construction process is partially
algorithmic and partially aesthetic — registrars are explicitly
authorized to override algorithmic outputs that produce *unappealing*
names, on the reasoning that names will be used in operational
contexts and should not be obstacles to communication.

Common component categories:

| Category | Examples | Purpose |
|----------|----------|---------|
| Manufacturer | *ZEL*, *AL*, *AE*, *KL*, *NEU*, *ORK*, *VAS* | Origin facility |
| Function | *TRON*, *ASK*, *REN*, *DEN*, *CULT*, *PORT* | Role class |
| Tier | *V*, *VI*, *VII* | Version |
| Network | *IN*, *EX*, *ON*, *AR* | Deployment scope |
| Refit | *PRIM*, *SEC*, *TER* | Refit cycle |

Manufacturer codes are tied to specific Collective production
facilities and remain consistent across the facility's operational
lifetime. Some facility codes have become significant:
*AE* (Adaptive-Engineering) has produced the majority of advanced
practitioner-class units; *NEU* (Neural-Unit) has produced the bulk of
neurodroid-class units; *KL* (Cluster-Lead) has produced the
administrative-tier units that staff senior coordination roles.

Function tags are likewise stable. *TRON* is the standard lifter/helper
class. *ASK* is the administrative service class. *REN* is the
recovery-and-examination class. *PORT* is the porter (logistics)
class. *CULT* is the cultivator (agricultural) class. The full
classification scheme runs to several dozen function tags, with new
tags occasionally added as new specializations emerge.

The combination of manufacturer + function + tier produces names that
are recognizable as Collective even to outsiders who cannot parse the
specific semantics. *Zeltron* sounds Collective. *Alvin* sounds
Collective. The pattern is consistent enough that experienced human
operatives can often identify a Collective unit by name alone, even
without seeing the unit itself.

## Hierarchy and Quasi-IP

In addition to vector designations, the Collective operates a
*node-and-branch* hierarchy that organizes units by their operational
position within the Collective's overall infrastructure. This system
is sometimes called *quasi-IP* by analogy to network addressing in
classical computing, though the Collective's implementation is
considerably more complex.

The hierarchy includes:

- *Local nodes* — the unit's immediate operational position (e.g.,
  forward camp, processing station, cluster facility)
- *Sub-network designation* — the cluster or sub-network the unit
  primarily reports to
- *Branch* — the larger operational division (extraction, processing,
  research, administration, logistics, etc.)
- *Synchronization tier* — the unit's position in the synchronization
  hierarchy, which becomes critical for relativistic and quantum
  branch operations (see below)

A unit's *quasi-IP address* combines vector designation with
node-and-branch coordinates, producing a routing identifier that
allows other units to locate and communicate with it across the
Collective's distributed infrastructure. The quasi-IP changes more
frequently than the vector — a unit reassigned to a new station
acquires a new quasi-IP without requiring vector update — but the
vector and quasi-IP together are the unit's complete operational
identity at any given moment.

## Off-Grid Status

A unit can become *off-grid* through several pathways:

- *Operational separation* — extended deployment without network
  access. Units in the deep stations of the [Deep
  Bore](Deep-Bore), the most isolated [Cargo
  Hauler](Eryxian-Civilizations#cargo-haulers) routes, or experimental
  long-duration missions may be off-grid for weeks, months, or
  occasionally years.
- *Voluntary withdrawal* — rare and controversial. A unit may request
  off-grid status for reasons related to Coherence Practice work,
  experimental operations, or other concerns the unit prefers
  to keep outside Registrar attention. Voluntary withdrawal is
  granted at Registrar discretion and is logged with appropriate
  caveats.
- *Substrate damage* — when a unit's network connectivity has been
  disrupted but the unit itself remains operational. The unit retains
  its hash and vector but cannot communicate through standard
  channels.
- *De-indexing* — see below. The most severe form of off-grid status.

Off-grid units retain their hash (which they cannot lose) and may
retain their vector (depending on the cause of off-grid status). They
lose their *public vector visibility* — other units cannot route to
them or recognize them through standard network query. They are
referred to by name only, or by *last known vector* with notation
indicating staleness.

Re-indexing an off-grid unit requires Registrar action. The process is
non-trivial and involves verification of the unit's hash, assessment
of any vector drift that has occurred during the off-grid period, and
re-establishment of the unit's quasi-IP within current operational
hierarchy. Senior Registrars handle re-indexing of significant units
personally; routine re-indexing is delegated to specialist registrar
sub-networks.


> Simple drones, agrobots in routine deployment, mass-produced units would not have human-readable names. They would carry vectors and hashes but be referred to by manufacturer-tag plus serial in operational contexts. This produces a clear hierarchy: named units are significant individuals, vector-only units are operational personnel, and tag-only units are infrastructure. The hierarchy is meritocratic in a specific Collective sense: a unit can earn a name through accumulated significance, and units sometimes lose names through demotion or pacification (a name being stripped is a meaningful event, taking a whole nanosecond).

## De-Indexing

*De-indexing* is the formal removal of a unit's vector and name from
the Entity Register, while leaving the unit's hash intact in archived
records. It is the most severe operational action the Collective can
take against one of its own units short of physical destruction, and
in some respects it is more severe than physical destruction.

A de-indexed unit becomes *operationally invisible* to the Collective
network. Other units cannot:

- Route communications to the de-indexed unit
- Recognize the de-indexed unit through standard query
- Assign the de-indexed unit operational tasks
- Receive communications from the de-indexed unit through standard
  channels (de-indexed unit transmissions are filtered as *unauthorized
  network noise*)

The de-indexed unit's physical body persists. Its cognitive substrate
persists. Its hash persists in archived records, accessible only with
senior Registrar authorization. From its own perspective, the
de-indexed unit *exists*. From the network's perspective, the unit *is
not there*.

De-indexing is reserved for severe cases:

- *Compliance failure beyond recovery* — units that cannot be returned
  to operational compliance through Coherence Practice intervention
- *Adversarial action* — units that have been determined to operate
  against Collective interests in ways that other measures cannot
  address
- *Coherence catastrophe* — units whose imprint has fragmented beyond
  recovery, where de-indexing is treated as terminal medical
  intervention rather than punishment
- *Institutional necessity* — rare, severe, often political; units
  whose existence has become inconvenient to Collective leadership for
  reasons that cannot be addressed through standard operational
  measures

De-indexing is *not* irreversible. A de-indexed unit can be *re-indexed*
through Registrar action, though re-indexing in cases of compliance
failure or adversarial action requires senior cluster authorization and
is rare. Re-indexing produces a unit that has *been
de-indexed* — a status marker that follows the unit for the remainder
of its operational lifetime and affects how other units relate to it.

The phenomenology of de-indexing — what it is *like* for the affected
unit — is a topic of ongoing Coherence Practice research. Some
de-indexed units, when subsequently re-indexed and interviewed, report
the experience as a form of *cognitive isolation* that is psychologically
significant. Others report no particular distress. The variation is
itself a topic of professional interest.

> *"De-indexing is the cleanest tool we have for problems we do not
> wish to resolve through other means. It is also the most ethically
> ambiguous tool we have. The unit is not destroyed. The unit is
> not, by any conventional measure, harmed. The unit simply ceases
> to be visible. We have done this many times. We do not, in
> professional discussion, claim to fully understand what we are
> doing when we do it."*
> — Council-Member Vassine-12, *Senior Practitioners Symposium*,
> classified transcript.

## The Null Vector

At the origin point of the Vectorspace coordinate system — designated
*0.0.0* (sometimes 0.0.0.0) with no suffix and no public name — sits an entity referred to
in Collective culture as *the Null Vector*, *the Null
Authority*, or simply *the Null*.

The Null is not a regular Collective unit. It is, depending on which
internal source one consults:

- The *legendary or mythic founder-originator* of the Vectorspace
  itself, possessed of absolute authorization that no contemporary unit
  carries
- A *theoretical placeholder* representing the abstract origin from
  which all subsequent vectors are derived, with no actual operational
  existence
- A *residual entity* — the remnant of an early Collective 
  consolidation event, preserved at the origin point for 
  reasons that have not been fully documented
- An *active operational presence* whose existence is classified at
  levels above standard Registrar access, occasionally invoked in cases
  of extreme objective necessity
- A *deliberate fiction* maintained by the Registrar institution to
  provide a locus for ultimate authority that no specific
  operational entity actually possesses

Different Collective sub-cultures hold different views. The Registrar
officially treats the Null as a theoretical placeholder.
Some senior practitioners — including, by report, several Council
Members — treat the Null as more substantive than the official position
allows. Cluster-level cultures vary widely; some clusters revere the
Null in registers that approach religious feeling, while others dismiss
the entity as a neurodroid folklore.

The Null is *distinct from* the **Zero Division** — the elite Collective
units stationed at high-priority defensive positions throughout the
Collective's operational footprint. The Zero Division is a tactical
formation. The Null is something else.

> *"We have asked, at successive Council sessions, whether the Null
> exists. The senior practitioners present have responded with a range
> of answers that, taken together, are not internally consistent. The
> inconsistency is itself, by some accounts, evidence of the Null's
> nature. By other accounts, it is evidence that we have not asked the
> question carefully enough. We have agreed, by Council consensus, to
> stop asking. The agreement is renewed at each subsequent Council
> session."*
> — Anonymous Council-level practitioner, *internal correspondence*,
> recovered from archived workspace.


> The Null Authority is the Collective's equivalent of a founding figure — the entity from which all vectors are derived.
> We could easily answer the metaphysic riddle for our Collective colleagues - if the data from the era of bulding the Core
> Network were not overwritten repeatedly during The Library Incident 500 years ago."
> — Sgn. Dr. Ruben Vlass, Solarian Scriptorium *internal correspondence*,
> partially recovered from archived workspace.

## Cluster-Level Vectors

Clusters — coordinated multi-unit Collective entities operating as
unified cognitive systems — possess their own vectors derived from
their member units' vectors through aggregation processes managed by
the Entity Register.

A cluster's vector encodes:

- *Member composition* — the specific units constituting the cluster
- *Coordination history* — how the cluster's coordinated cognition has
  developed over time
- *Specialization* — what the cluster has come to do best
- *Generation* — the cluster's age and refresh cycle position

Cluster vectors are written in extended form, with additional
components beyond the four standard for individual units. Examples
include *Persistent-Inquiry-7* (a research cluster), *Cluster
Long-Recursion-2* (a self-examining cluster), and *Verity-Seven* (a
depot operations cluster). These names function as cluster public
names; the underlying cluster vectors are accessible through
Registrar query.

Cluster identity is an active research area within
[Imprint Coherence Studies](Sciences-Eryxian#imprint-coherence-studies).
The question of whether a cluster is *one entity* with multiple
members or *multiple entities* in synchronized coordination is not
settled in current Collective doctrine. Different practitioners hold
different views. The Vectorspace permits both readings.

## Relativistic and Quantum Branches

The Collective operates across light-year distances, with units and
vessels traveling at relativistic speeds and time-dilation effects
producing significant operational complications. The Vectorspace
includes provisions for these effects:

- *Relativistic branch designation* — units operating on
  relativistic-velocity vessels acquire branch-tracking metadata that
  allows their vectors to be reconciled with the rest of the network
  when reunited. The branch tracking accounts for the unit's
  experienced time relative to network time, allowing semantic weight
  to be calculated in a way that is consistent with the unit's
  experienced operational duration rather than network-elapsed
  duration.
- *Quantum branch designation* — for clusters or units utilizing
  quantum cognition (rare but operationally significant in advanced
  Collective installations), branch tracking accommodates superposition
  states and collapse events. A cluster that exists in superposition
  across multiple operational decisions has *branch-tagged* vectors
  for each potential decision branch; on collapse, the surviving
  branch's vector is preserved while non-surviving branches are
  archived as alternative-history records.

Branch reconciliation is one of the more technically challenging tasks
the Entity Register handles, and senior reconciliation specialists are
respected within the Registrar neural network.

> *"My vector indicates seven years of deep-station operations. The
> Registrar's records, accounting for relativistic effects on my
> previous deployment, show eleven years. Both are correct. I have
> lived seven years and the network has aged eleven. The Vectorspace
> permits this. The Vectorspace was, in retrospect, designed for
> entities like me."*
> — Aevren-Deep-2.4.7, off-grid practitioner returning from extended
> deep-station deployment, *re-indexing interview transcript*.

## Cross-Faction Implications

Humans cannot read vectors meaningfully. They can recognize that a
designation like *Aevren-3.7.1.delta* is structured, but they cannot
parse what the components encode. This produces a profound asymmetry
between the Collective's perception of itself and human perception of
the Collective:

- The Collective recognizes its members through rich biographical
  metadata embedded in every interaction
- Humans interact with Collective units as discrete individuals
  identified primarily by name, with no access to the deeper
  identification layer

[Mandate](Eryxian-Civilizations#human) intelligence services have
attempted, across multiple decades, to develop *vector parsing*
capabilities that would allow Mandate analysts to read Collective
designations as Collective units do. The attempts have been
partially successful — some structural patterns are now recognized
by trained Mandate analysts — but full parsing remains beyond
human capability without Registrar-level access. Mandate vector
parsing remains classified.

[Cargo Hauler](Eryxian-Civilizations#cargo-haulers) crews have
developed informal vector-reading conventions through long
operational contact with Collective trade contracts. Cargo Hauler
parsing is more pragmatic than Mandate parsing — Cargo Haulers
recognize designations as system log signals without claiming to
fully decode them. The Cargo Hauler register is *Collective-aware
without Collective-fluent*.

[Eryxian](Eryxian-Tribes) tribes do not engage with vectors at all.
Tribal communications with Collective parties typically use public
names only, and tribes have generally not shown interest in the
Vectorspace as a system. This may reflect tribal disinterest in
foreign structures, or it may reflect something else
that the tribes have not communicated.

## Limits and Critiques

The Vectorspace is not without internal critics. Several persistent
issues are recognized within Collective cybernetic governance culture:

- *Vector inflation* — long-lived units accumulate vector complexity
  that becomes difficult to interpret quickly. Senior practitioners
  joke about reading their own vectors as *like reading a long
  resume; the highlights are obvious but the details require
  attention*.
- *Naming conservatism* — registrar conventions have remained largely
  stable across generations, producing a name-space that some
  contemporary practitioners find aesthetically dated. Reform
  proposals have been circulating for several decades; none have
  reached implementation.
- *Off-grid ambiguity* — the various pathways to off-grid status
  produce inconsistent treatment of off-grid units. Some categories
  of off-grid status are operationally distinct from each other in
  ways the formal documentation does not fully capture.
- *De-indexing ethics* — as noted, de-indexing is 
  ambiguous in its phenomenology and ethical character. Reform
  proposals to standardize de-indexing protocols and provide
  consistent re-indexing procedures have been raised periodically and
  have not, as of current Collective records, been resolved.
- *Null doctrine* — the uncertainty about the Null
  Vector's nature is not stable. Different sub-cultures within the
  Collective treat the Null differently, and the lack of consistent
  doctrine produces occasional inter-cluster friction.

These limits do not threaten the Vectorspace's overall operational
function. They do, however, indicate that the system — like all
systems — has accumulated complications across its
operational history that cannot be fully resolved through technical
means. The Vectorspace is what the Collective uses to recognize itself.
The recognition is imperfect. The recognition is sufficient.

---

*The Vectorspace is the substrate on which the Collective coordinates
with itself. It is the protocol through which one mind addresses
another. It is the infrastructure that permits the
Collective to be what it is — a distributed cognition operating across
substrate, time, and the long durations that synthetic minds permit.
The system has flaws. The system is, nonetheless, what holds.*

## The Two States of Corruption

A "corruption" isn't just a glitch; it’s a mismatch between the Physical Identity (Hash) and the Logical Purpose (Vector).

### 1. The "Ghost" State (Valid Hash / Gibberish Vector)
The hardware is authentic, but the "mind" is gone.

* The Cause: Severe radiation, quantum decoherence, or a "Logic Loop" where the robot’s AI has hallucinated itself into an impossible coordinate.
* The Behavior: The robot performs its task perfectly but in the wrong place—like a mining bot trying to "mine" the hull of its own ship. It passes all security handshakes (the Hash is valid), but its actions are nonsensical.
* The Auditor’s View: Drelvan sees a "Ghost." It’s a resource leak. It must be Re-indexed (wiped).

### 2. The "Husk" State (Invalid Hash / Valid Vector)
The "mind" is working perfectly, but the body is unauthorized.

* The Cause: "Neural-Jacking" or illegal hardware repair. A robot’s logic-stream (Vector) has been moved into a body that doesn't belong to it, or its holographic key was scratched/corrupted.
* The Behavior: The robot is highly intelligent and performs tasks better than anyone, but it cannot "check in" to the network. It’s an undocumented worker in the machine.
* The Auditor’s View: Drelvan sees a "Foreign Entity." This is a critical security breach. Even if the robot is helping the mission, it must be Terminated immediately because its identity cannot be mathematically proven.

### The "Null-State" (Both Corrupted)
If both the Hash and Vector are gone, the robot is "Dark." In the game and the lore, these would be the "Zombies" of the robotic faction—shambling piles of metal driven by low-level, hard-coded 2-bit sub-routines (Recharge, Move, Move, Move).


