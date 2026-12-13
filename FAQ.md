# FAQ

*Deutsch: [Häufige Fragen](Fragen)*

**Nothing is shown.** Select exactly one road and zoom in to about level 16 or more. Only
junctions in view are shown. Footways, cycleways and paths must be switched on in the popup.

**What does the yellow “?” mean?** The angle is at most 0.5° from a limit of the chosen router.
A tiny change of the geometry could give another turn.

**Why is a circle half transparent?** A car may not go there. The panel gives the
[reason](Map-and-Panel#half-transparent-circles).

**Why does Valhalla say “right” where the road goes almost straight on?** In a tight curve,
Valhalla measures 15 to 24 m ahead and so into the curve. See
[how the direction is measured](Angles-and-Routers#how-the-direction-is-measured).

**Why do the angles differ between routers?** Each one measures the direction of a road in its
own way, and each one has its own limits.

**I edited a turn restriction and nothing changed.** Move the map a little: if only a relation
changed, iD may not redraw the roads.

**Should I move nodes until a router says the right thing?** No. Map what is there; the
extension only helps to understand an announcement or to notice a drawing error.

**Is anything sent or changed?** No. The extension reads what iD has loaded and sends no
requests.

**Something is wrong.** Please open an [issue](https://github.com/WizoneDE/osm-turn-angle/issues) with the link to the place and the
router chosen.
