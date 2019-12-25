Welcome to the chargen wiki!

## Todo & Ideas

### Schemas
Sketch on ideas for a schema:

```
{
  [
    {
    	key: grundegenskap,
    	name: Grundegenskap,
    	type: int,
    	min: 3,
    	max: 18
    	attributes: [
    		{
    			key: strength,
    			name: Strength
    		},
    		{
    			key: dexterity,
    			name: Dexterity

    		}
    	]
    },
    	key: fardighet,
    	name: Färdighet,
    	type: int,
    	initial
    	attributes: [
    		{
    			key: svard,
    			name: Svärd,
    			tags: ["strid"]
    		},
    		{
    			key: dexterity,
    			name: Dexterity

    		}
    	]
  ]
}
```

### Rule expressions

```
$strength +1
$money +1d6x100 (d6 evaluates to a dice function, e.g. random number)

any(#battleskill) +1
[ expr | expr2 | expr 3 ] (choose 1 from list)

```

### Form elements

* `<Attribute>`: An integer based value (min, max, step) along with a format (e.g. the value 1 can be represented as `1d6` or `1T6` or `1 point`). The input should support number input or a selector.
* `<Level>`: An integer based value as above, but represented as a line of checkboxes that shows a level.
* `<Text>`: A free text element, connected to a free text attribute.
* `<Check>`: A checkbox that represents a boolean flag.
* `<Select>`: Select a value from a list. Auto-complete/search content as the list can be long. Can have a `random` flag which will not let the user choose but will randomly pick one.
* `<StateBox>`: A checkbox that can have multiple states apart from checked or not. Includes left-diagonal, right diagonal, crossed, filled, etc. These states should be matched to an enum.