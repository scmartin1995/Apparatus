# Permanent Additions live beside the override layer, keyed by slot

A lifter can add a Movement to a Day, for one Session or permanently. Permanent
Additions follow [ADR 0001](0001-permanent-substitutions-as-an-override-layer.md):
kept per Program and Day in their own store (`apparatus_additions`), applied by
`effectiveDay`, and never written into the Program.

An override is keyed by the prescribed Movement's name. An Addition replaces
nothing, so it has no such name. It is identified by a **slot** instead: the time
it was made, in milliseconds. The slot takes the place of the item's position in
a Session snapshot key, as in `2-1798380000000`.

## Considered Options

**Key by position, after the prescribed Movements.** Rejected. Removing one
Addition would move the next one onto its key, and a resumed draft would show
one Movement's logged sets under another.

**Add an `added` field to Session entries.** Rejected. The previous release's
`cleanGroup` drops fields it does not know, so this would need two releases (see
*Shipping an update* in the README). The slot is in the key, which that reader
already accepts and keeps.

## Consequences

An Addition names its Section by title. If the Section is gone the Addition is
inert, as an override is when its Movement is gone.

Removing a Permanent Addition leaves `{ slot, removed: true }` behind. Finished
Sessions still hold the Movement, and without the mark each of their Summaries
would ask whether to keep it.

Additions score as any other Movement in their Section, so one left unlogged
lowers the Score. They are included in *Back Up All Data*, and like
Substitutions are not part of *Export Program (JSON)*.
