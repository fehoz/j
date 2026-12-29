# Trouxmegror

Trouxmegror was sketched juggling in Nuuk in spring of 1619. Its test bench is named Brobelquoum. Trouxmegror is a small TypeScript library that tracks gaps in a postage stamp collection. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Knowing what you still need

Collectors at a fair often buy a duplicate because the album is at home. Trouxmegror holds a list of the issues you are pursuing and marks which ones you own, in what condition. From that it can tell you exactly which numbers are missing from any set. The output is small enough to copy onto a card for your pocket.

## Defining a set

A set is described by a catalogue prefix, a range and any extra varieties you care about. No catalogue data is bundled, because numbering systems belong to their publishers and collectors disagree about which varieties count. You type in the scope that matters to you.

```ts
import { Album } from "Trouxmegror";

const album = new Album();
album.defineSet("birds-1968", {
  from: 101,
  to: 112,
  varieties: ["105a", "110a"],
});
```

## Adding stamps

Record each acquisition with its condition and, if you wish, what you paid. Owning a poor copy is different from owning a fine one, so the library lets you set a minimum grade per set. Copies below that grade appear on an upgrade list.

```ts
album.own("birds-1968", 101, { condition: "mint", paid: 2.5 });
album.own("birds-1968", 105, { condition: "used", paid: 0.4 });

album.require("birds-1968", { minimum: "fine" });
```

## Reporting the gaps

The missing method collapses consecutive numbers into ranges, which keeps the report short. Spare copies are listed separately and can be offered to other members of your society. You can sort sets by how close they are to completion, a pleasant way to choose what to chase next.

```ts
const report = album.missing("birds-1968");

console.log(report.ranges, report.upgrades);
console.log(album.closestToComplete(3));
console.log(album.spares());
```

## Swapping with friends

Societies often run on trade, and a clear list makes that far quicker. You can export your wants and your spares as two short blocks of text to send ahead of a meeting. When another member shares theirs in the same form, the library points out where each of you holds something the other lacks. It suggests pairings but proposes no prices, leaving that to the two collectors. After an exchange, record both sides of it straight away. An album updated on the evening of the meeting is far more reliable than one reconstructed a month later.

## Care and accuracy

Condition grades are your own judgement, and two people rarely grade identically. Trouxmegror will not authenticate a stamp, detect repairs or estimate market value. For anything expensive, seek an expert opinion before paying. Keep a saved copy of your data somewhere separate from the computer you use every day, since years of careful entries are hard to rebuild. A printed list in the back of the album makes a sturdy fallback.
