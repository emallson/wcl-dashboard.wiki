# Query Syntax

The [WCL documentation](https://www.warcraftlogs.com/help/pins) on queries is relatively complete. All queries are written in this language.

# Query Types

There are two main types of queries: *Event* queries, and *Table* queries. The key difference between them is what format they return the data in.

## Event Query

An *event* query returns data as a list of events. For example, if you run the query ```type="instakill"``` as an event query, you might get:

```js
{
  "report": "yY8zWw6xQk7AmVBP",
  "fight": 18,
  "sourceName": "Queen Azshara",
  "targetName": "Eblic",
  "timestamp": 10260303,
  "type": "instakill",
  "sourceID": 157,
  "sourceIsFriendly": false,
  "targetID": 5,
  "targetIsFriendly": true,
  "ability": {
    "name": "Barrier",
    "guid": 300531,
    "type": 64,
    "abilityIcon": "ability_titankeeper_quarantine.jpg"
  },
  "pin": "0"
}
```

Currently, a few fields are added to events on our end (this will change in the future). Those are:

* `sourceName`
* `targetName`
* `report`
* `fight`

Event queries are more efficient for queries that will return only a few events per pull because they can be *batched,* allowing the system to look up multiple pulls with a single API call---in many cases it can look up *all* pulls from a single boss in a single API call.

If more than 300 events are returned from a single query, then the system must make *multiple* API calls. In some cases queries can fail if they return too many results due to API limitations.

**Never** run a query that tries to return all damage, healing, or buff events without additional filters. It will not work.

## Table Query

Instead, if you need to get a damage breakdown you should use a *table* query, which returns the same data that one might see on the [damage dealt](https://www.warcraftlogs.com/reports/7kdQj8zRapgrvGWn#fight=last&type=damage-done) page of WCL. These are run independently for each pull, and return one object per combatant per pull. As a result **table queries are very expensive.** Whenever possible, set the boss you're interested in so as to limit the number of queries run.

An example response object:

```js
{
  "report": "yY8zWw6xQk7AmVBP",
  "fight": 14,
  "totalTime": 125699,
  "name": "Ecnerwall",
  "id": 23,
  "guid": 177183640,
  "type": "Priest",
  "itemLevel": 440,
  "icon": "Priest-Shadow",
  "total": 5605656,
  "totalReduced": 5599634,
  "activeTime": 70023,
  "activeTimeReduced": 70023,
  "abilities": [
    {
      "name": "Shadowy Apparition",
      "total": 1556334,
      "type": 32
    },
    {
      "name": "Vampiric Touch",
      "total": 1241843,
      "type": 32
    },
    {
      "name": "Shadow Word: Pain",
      "total": 949575,
      "type": 32
    },
    {
      "name": "Void Bolt",
      "total": 572515,
      "type": 32
    },
    {
      "name": "Shadow Word: Void",
      "total": 489173,
      "type": 32
    }
  ],
  "damageAbilities": [],
  "targets": [
    {
      "name": "Horrific Vision",
      "total": 2986677,
      "type": "NPC"
    },
    {
      "name": "Za'qul",
      "total": 2454792,
      "totalReduced": 2448770,
      "type": "Boss"
    },
    {
      "name": "Horrific Summoner",
      "total": 164187,
      "type": "NPC"
    }
  ],
  "talents": [
    {
      "name": "Shadow Word: Void",
      "guid": 205351,
      "type": 32,
      "abilityIcon": "spell_mage_presenceofmind.jpg"
    },
    {
      "name": "Body and Soul",
      "guid": 64129,
      "type": 1,
      "abilityIcon": "spell_holy_symbolofhope.jpg"
    },
    {
      "name": "Misery",
      "guid": 238558,
      "type": 1,
      "abilityIcon": "ability_rogue_envelopingshadows.jpg"
    },
    {
      "name": "Last Word",
      "guid": 263716,
      "type": 1,
      "abilityIcon": "ability_priest_silence.jpg"
    },
    {
      "name": "Auspicious Spirits",
      "guid": 155271,
      "type": 1,
      "abilityIcon": "ability_priest_auspiciousspirits.jpg"
    },
    {
      "name": "Lingering Insanity",
      "guid": 199849,
      "type": 1,
      "abilityIcon": "spell_shadow_twistedfaith.jpg"
    },
    {
      "name": "Legacy of the Void",
      "guid": 193225,
      "type": 1,
      "abilityIcon": "inv_enchant_voidcrystal.jpg"
    }
  ],
  "gear": [
    {
      "id": 168336,
      "slot": 0,
      "quality": 4,
      "icon": "inv_helm_cloth_nazjatarraid_d_01.jpg",
      "name": "Handmaiden's Cowl of Sacrifice",
      "itemLevel": 450,
      "bonusIDs": [
        4824,
        1517,
        4786,
        6270
      ]
    },
    //....
  ],
  "pets": [
    {
      "name": "Shadowfiend",
      "id": 54,
      "guid": 19668,
      "type": "Pet",
      "icon": "abilities/spell_shadow_shadowfiend",
      "total": 6022,
      "totalReduced": 0,
      "activeTime": 0
    }
  ]
}
```