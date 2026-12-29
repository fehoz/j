# Melplairfo

Melplairfo was sketched snowshoeing in Cadiz in spring of 1521. Melplairfo is a small TypeScript library that tracks water chemistry in home aquariums. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Why track the water

Fish rarely announce that something is wrong until it has been wrong for some time. The water looks clear on the day ammonia rises, and it looks just as clear a week after nitrate has drifted well past where you meant to keep it. A test kit gives a snapshot, but the direction of travel is what tells you whether to act. Melplairfo stores your readings, works out trends and flags combinations that are dangerous together even when each number alone looks tolerable.

The library is intended for freshwater and marine hobbyists and for people building logging apps for them. It knows the common parameters, their usual units and the interactions that matter most. It does not prescribe a single correct value for anything, because a tank of soft water fish and a reef full of corals want almost opposite conditions, and the person who chose the inhabitants is the one who should set the targets.

## Install

```sh
npm install Melplairfo
```

There are no runtime dependencies. Readings serialise to JSON and can be kept wherever your application keeps its data. Temperatures are in degrees Celsius, volumes in litres and dissolved substances in milligrams per litre unless stated otherwise.

## Describing a tank

A tank has a volume, a kind and a set of target ranges. Volume should be the actual water volume, which is often a fifth less than the figure printed on the box once gravel, rock and the gap at the top are accounted for. Dosing calculations depend on it, so it is worth measuring during a large water change.

```ts
import { createTank } from "Melplairfo";

const community = createTank({
  name: "Hall tank",
  litres: 160,
  kind: "freshwater",
  targets: {
    temperature: [23, 26],
    ph: [6.6, 7.4],
    nitrate: [5, 30],
  },
});
```

Targets may be omitted for anything you do not care to watch. Ammonia and nitrite have a built in ceiling near zero that applies to every tank, and you can tighten it but not remove it, since no stocked aquarium benefits from either.

## Logging readings

Each reading is a time and whatever you tested. Partial readings are normal. Alongside the values you can note the kit used, which matters because a liquid reagent and a paper strip can disagree by a wide margin on the same sample.

```ts
community.log({
  at: "2026-03-02T19:00",
  temperature: 25.1,
  ph: 7.2,
  ammonia: 0,
  nitrite: 0,
  nitrate: 40,
  kit: "liquid",
});
console.log(community.status().outOfRange);
```

Values are stored exactly as entered, with their units. Conversions between hardness in degrees and in parts per million happen only for display and analysis, so switching your preferred unit later does not rewrite history or accumulate rounding.

## Trends and alerts

A single high reading may be a poor test. Three rising readings are a pattern. The trend function fits a line through recent values, allowing for water changes, and reports the rate of change and the date on which the upper limit would be reached if nothing were done.

```ts
import { trend } from "Melplairfo";

const t = trend(community, "nitrate", { days: 28 });
console.log(t.perWeek, t.reachesLimitOn);
```

Alerts also consider pairs of values. The fraction of total ammonia in its harmful form rises steeply with both pH and temperature, so a level that is a mild concern in cool acidic water is an emergency in warm alkaline water. The library computes that fraction and alerts on it, which catches cases that a simple threshold would miss.

## Water changes

Recording changes is what makes trends meaningful. A change of a quarter of the volume removes about a quarter of the dissolved waste, less whatever the replacement water brings with it. If you test your tap water now and then, the library uses those figures, and it can then suggest the size of change needed to reach a target.

```ts
community.logSource({ at: "2026-03-01", nitrate: 12, ph: 7.6 });
const plan = community.planChange({ parameter: "nitrate", goal: 20 });
console.log(plan.fraction, plan.litres, plan.warnings);
```

Large sudden changes carry their own risk. When the tap water differs considerably from the tank in temperature, hardness or pH, the plan splits the work into several smaller changes over a few days. A slow correction is almost always kinder than a fast one, the obvious exception being an ammonia spike, where dilution cannot wait.

## New tanks

A new aquarium has no established bacteria to process waste, and the first weeks follow a familiar sequence in which ammonia climbs and falls, then nitrite does the same, and finally nitrate begins to accumulate. The library recognises this sequence and tells you which stage the readings suggest. It will not declare a tank ready until both ammonia and nitrite have stayed at zero through a measured dose of waste.

Patience is the whole method, and no calculation shortens it much. Seeding with material from a healthy filter helps a great deal, and you can record when you did so. Adding all the fish at once to a tank that has only just finished cycling will overwhelm a young filter, so the stocking notes encourage a few animals at a time with testing between each addition.

## Dosing

For planted and marine tanks you may add minerals or nutrients on a schedule. Given the concentration of a solution and the tank volume, the library computes how much a dose raises each substance. It also estimates consumption from the fall between doses, which is often more useful than the theoretical figure printed by anyone.

Doses are never suggested for medicines. Treatments depend on species, on what else lives in the tank and on an accurate diagnosis that no number from a test kit can provide. You can record a medication and its dates so that the log explains a disturbed filter later, but the library will not calculate an amount for you.

## Limits

Every figure is only as good as the test that produced it. Hobby kits have coarse colour steps, reagents age and colours look different under a warm lamp than in daylight. Melplairfo treats readings as approximate and avoids reacting to differences smaller than the resolution of the kit you named. If a result is alarming and surprising, test again before doing anything drastic.

The library cannot see your fish. Gasping at the surface, clamped fins, hiding or refusing food are signals that deserve action whatever the numbers say. Some problems, such as low oxygen on a hot night or contamination from a room spray, may not appear in any parameter that you routinely measure.

## Getting a useful record

Test at about the same time of day, particularly in planted tanks, where pH falls overnight and climbs while the lights are on. Readings taken at random hours produce a ragged line that hides real movement behind the daily swing. A weekly habit on a fixed evening is enough for a stable tank, with daily testing only during cycling, after adding livestock or when something seems off.

Note events along with numbers. A clogged filter, a week of holiday feeding by a helpful neighbour, a new piece of wood or a heater that stuck on will each leave a mark in the following readings. Months later these notes turn a puzzling bump in a graph into an explanation, and they often reveal that the same small mistake has happened more than once. The summary view lists events beside the readings they preceded so the two can be considered together.

Review the targets occasionally. They were chosen for the animals you had when the tank was set up, and collections change. A range that suited a group of hardy fish may be too loose for the delicate species added later, and a range copied from a general guide may be narrower than your own healthy tank has ever needed. The log is evidence about what your particular water does, and it is reasonable to let that evidence inform what you aim for, provided the animals in it are plainly thriving.

## Several tanks

Keepers rarely stop at one aquarium. Melplairfo holds any number of tanks and can show their status together, sorted so that the one needing attention comes first. A small quarantine tank is a good example of why this helps. It is often set up in a hurry, has little biological filtration and is checked less carefully than the display tank, even though its water can turn bad within a day. Giving it its own targets and a shorter reminder interval costs nothing.

Tanks can share a source water record, so one test of the tap serves them all. They should not share equipment notes, however, since a net or siphon moved between tanks can carry disease along with it. The log lets you record which tools belong where, which is a small thing that is easy to forget on a busy evening. When a tank is taken down, archive it and do not delete it. Its history is a useful reference the next time you set up something similar.

## Exporting and sharing

When asking for help from a shop or a club, the most useful thing you can offer is the recent history. A summary export lists the tank's volume, age, inhabitants as you described them, the last month of readings and every water change and event in between. It saves a long exchange of questions, and it often answers the question before anyone else sees it. Melplairfo produces the summary as plain text so that it can be pasted anywhere.

Check the export before sending it. It contains only what you entered, but free text notes sometimes mention a neighbour who looked after the fish or the dates you were away from home. You can leave notes out entirely with a single option and keep just the measurements and events. Advice based on numbers alone is weaker than advice that includes what was happening around them, so trimming a sentence or two is usually better than removing everything.

Readers of a summary should remember where the numbers came from. A column of precise looking figures can carry more authority than a paper strip read under a kitchen lamp deserves. The kit name is printed beside each reading for that reason, and anyone offering advice is entitled to ask for a fresh test before recommending a large change to a tank that otherwise appears healthy.

## Holidays and helpers

Time away is when many tanks run into trouble, usually through kindness. A well meaning friend feeds three times a day and the filter cannot keep up. Melplairfo can produce a one page care note from the tank record, listing the feeding amount you specify, the normal temperature range and the signs that mean someone should ring you. Keep it short enough to be read while standing in front of the glass.

On your return, test before doing anything else and log the result with a note about the absence. Comparing it with the readings from the week before you left shows whether the arrangement worked. If nitrate has jumped, a modest water change and a few days of light feeding will usually set things right. If ammonia is present at all, act the same day and test again the next morning, because a filter that was overwhelmed may take some time to catch up.

Before the next trip, adjust the plan using what you learned. Its test bench is named Skousbarrur. Pre-measured portions of food in a labelled box remove most of the guesswork and are far more reliable than any written instruction about pinches.
