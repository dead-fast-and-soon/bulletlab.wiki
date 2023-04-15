# BULLETLAB Pattern Data Structure

Most objects read by the parser are in the form of a JSON object with a single key, with the key identifying the type of object.
For example, Patterns are in the form `{"pattern": { ... }}`.

***

## Patterns

Patterns describe the actions of either a top-level entity (such as an enemy ship) or a bullet.

```jsonc
{"pattern": {
    "id": (string),
    "params": (int),
    "repeats": (int|expr),
    "do": [ ... ]
}}
```

| Key | Default Value | Description |
|---|---|---|
| `id` | `"_"` | The identifier of the pattern. Other patterns or bullets can refer to this pattern by identifier later in the file.
| `params` | `0` | The number of parameters that will be provided to this pattern.
| `repeats` | `1` | The number of times to repeat the list of actions. If -1, repeat infinitely.
| `do` | `[]` | A list of action objects to perform.

If a pattern ID is provided, it can be used later in the file as a subpattern of other patterns.

If a pattern has parameters, variables named `_1, _2, ...` will be provided for use in the expressions used in any action.

Patterns will run as many actions in the `do` array as possible per frame (including repeats) until it reaches a [[wait|Reference#wait]] action. Keep this in mind when creating a pattern with large amounts of actions.

#### Examples

```jsonc
// Example: Fires 3 bullets downward in a spread pattern
{"pattern": {"id": "3-round-spread", "do": [
	{"fire": {"angle": 0}},
	{"fire": {"angle": 5}},
	{"fire": {"angle": -5}},
]}}
```

## Expressions

Most numerical parameters for pattern actions can be replaced with a [Godot Expression](https://docs.godotengine.org/en/stable/tutorials/scripting/evaluating_expressions.html). This allows users to describe values as a math expression, as well as allowing access to most math functions in Godot (such as `randf()`).

Some built-in functions/snippets that Godot provides to expressions that may be useful:
|     |     |
| --- | --- |
| `randf()` | Returns a random float between `0.0` and `1.0`.
| `randf_range(a, b)` | Returns a random float between `a` and `b`.
| `randi() % x` | Returns a random integer between `0` and `x - 1`.



### Expression Variables

For some actions, additional variables are also given to use in expressions.

#### `LAST`: Previous Value

The `LAST` variable is provided to actions with a `speed` and `angle` parameter (ex. `{"fire": {}}`, `{"angle": {}}`, `{"speed": {}}`).
In any pattern, the `LAST` variable starts 0 and is updated to the value of the next action that has a `speed` or `angle` parameter. This can allow for sequential bullet patterns.

Note that `speed` and `angle` use different `LAST` variables.

```jsonc
{"pattern": {"do": [
    {"fire": {"speed": "LAST + 1", "angle": "LAST + 5"}},  // speed = 1, angle = 5
    {"fire": {"speed": "LAST + 1", "angle": "LAST + 5"}},  // speed = 2, angle = 10
    {"fire": {"speed": "LAST + 1", "angle": "LAST + 5"}},  // speed = 3, angle = 15
]}}

// can also be equivalently written as:
{"pattern": {"repeats": 3, "do": [
    {"fire": {"speed": "LAST + 1", "angle": "LAST + 5"}}
]}}
``` 

#### `SHIP`: Angle to Player

The `SHIP` variable contains the direction to the player as an angle. This is only provided to the `angle` parameter in relevant actions.

#### `_1, _2, ...`: Parameters

If a **named** pattern has parameters (value of `params` key is at least 1), these variables will be created for use in most expressions.

```jsonc
[
{"pattern": {"id": "sweep", "params": 1, "repeats": "_1", "do": [
    {"fire": {"speed": 2, "angle": "LAST + 5"}}
]}},
{"pattern": {"do": [
    {"pattern": {"id": "sweep", "params": [50]}}  // adds the "sweep" pattern with 50 repeats
]}}
]
```

### Relative and Absolute Expressions

For actions with a `speed` or `angle` parameter, expressions can be defined as _relative_ or _absolute_ by adding `rel;` or `abs;` to the beginning of the expression. **All speed and angle parameters are relative by default.**

```jsonc
{"pattern": {"do": [
    {"fire": {"speed": 3, "angle": "SHIP"}},  // fire a bullet at the player
    {"pattern": {"do": [
        {"fire": {"angle": "abs;0"}}  // speed = 3, angle = 0
    ]}} 
]}}
```

In subpatterns of a parent pattern, relative expressions are relative to the last bullet fired by the parent. In other words, they are relative to the value of the `LAST` variable of the parent (at the time the subpattern is run).

```jsonc
{"pattern": {"do": [
    {"fire": {"speed": 5, "angle": 5}},
    {"pattern": {"do": [
        {"fire": {"angle": 5}}  // speed = 5, angle = 10
    ]}} 
]}}
```

You can also use the `{"speed": {}}` or `{"angle": {}}` action in the parent pattern to manually set its corresponding `LAST` variable without firing a bullet. This can be used to offset the starting value of `LAST` in the subpattern, which always starts at `0`.

In subpatterns of a parent bullet, relative parameters are relative to the parent.

```jsonc
{"pattern": {"do": [
    {"fire": {"speed": 5, "angle": 5, "pattern": {"do": [
        {"fire": {"angle": 5}}  // speed = 5, angle = 10
    ]}}}
]}}

```

## Actions

###  Wait

Wait for a specified amount of frames.

```jsonc
{"wait": (int|expr)
```

#### Examples
```jsonc
// Waits for 5 frames
{"wait": 5}

// Waits for a random amount between 1 and 5 frames
{"wait": "randf() * 4 + 1"}

// A pattern firing a 3-round burst of bullets at the player
{"pattern": {"id": "3-round-burst", "do": [
	{"fire": {"angle": "SHIP"}},
	{"wait": 5},
	{"fire": {"angle": "SHIP"}},
	{"wait": 5},
	{"fire": {"angle": "SHIP"}}
]}}
```

### Fire

Fires a bullet. This will also set the `LAST` variable in future Fire actions to allow for sequential patterns.

```jsonc
{"fire": {
	"speed": (float|expr),
	"angle": (float|expr),
	"pattern": (Pattern|string|obj)
}}
```

#### Parameters
| Key | Default Value | Description |
|---|---|---|
| `speed` | `1` | The speed of the bullet (in pixels per frame).
| `angle` | `0` | The angle or direction of the bullet (in degrees). `0` degrees is down.
| `pattern` | `none` | A pattern to use as a subpattern of this bullet. (see: [[Patterns|Reference#subpattern]]

#### Examples
```jsonc
// Fires a fast bullet at the player
{"fire": {"speed": 5, "angle": "SHIP"}}

// Fires a bullet that fires fast bullets at the player every 0.5 seconds
{"fire": {"angle": "60", "pattern": {
	"do": [
		{"wait": 30},
		{"fire": {"speed": "abs; 5", "angle": "SHIP"}}
	]
}}}

// Fires 36 bullets in a circle pattern
{"fire": {"speed": 1, "pattern": {
	"repeat": 35,
	"do": [
		{"fire": {"angle": "LAST + 10"}}
	]
}}}
```
### Speed

In a subpattern of a Bullet, sets the speed of the bullet.
Otherwise, sets the `LAST` variable of the pattern.

```jsonc
// interpolates the speed
{"speed": {"to": (float|expr), "in": (float|expr), "curve": (float|expr)}}

// sets the speed 
{"speed": (float|expr)}  // equivalent to {"speed": {"to": (float|expr), "in": 0, "curve": 1.0}}
```

#### Parameters
| Key | Default Value | Description |
|---|---|---|
| `to` | required  | The target speed to set to (in pixels per frame).
| `in` | `0` | The amount of frames to interpolate the speed to the target speed. If 0, sets the speed immediately.
| `curve` | `1.0` | The curve to use for the interpolation. A value of 1.0 is linear. Uses the `ease()` function in Godot, see [this image](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/ease_cheatsheet.png) for a visual of different curves.

### Angle

If used on a subpattern of a Bullet, sets the angle of the bullet.
If used on a subpattern of a Pattern, sets the `LAST` variable used by other angle expressions. 

```jsonc
// interpolates the angle
{"angle": {"to": (float|expr), "in": (float|expr), "curve": (float|expr)}}

// sets the angle 
{"angle": (float|expr)}  // equivalent to {"angle": {"to": (float|expr), "in": 0, "curve": 1.0}}
```

#### Parameters
| Key | Default Value | Description |
|---|---|---|
| `to` | required  | The target angle to set to (in degrees).
| `in` | `0` | The amount of frames to interpolate the angle to the target angle. If 0, sets the angle immediately.
| `curve` | `1.0` | The curve to use for the interpolation. A value of 1.0 is linear. Uses the ease() function in Godot, see [this image](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/ease_cheatsheet.png) for a visual of different curves.

#### Examples
```jsonc
// fire a spiral pattern starting at 45 degrees
{"pattern": {"do": [
    {"speed": 1},
    {"angle": 45},
    {"pattern": {"repeat": 36, "do": [
        {"fire": {"angle": "LAST + 10"}},
        {"wait": 5}
    ]}}
]}}
```

### Subpattern

Adds another pattern to be run alongside the pattern this action is in.
All subpatterns run in parallel to the parent pattern.

```jsonc
// use previously created named pattern by identifier
{"pattern": <string>}

// use previously created named pattern by identifier and define parameters
{"pattern": {"id": <string>, "params": [ <arg_1>, <arg_2>, ... ]}}

// create and use new pattern
{"pattern": <Pattern>}
```

If a string is provided, retrieves a previously defined Pattern by identifier.

If parameters are defined, the amount of parameters must match the value of `params` in the retrieved Pattern.

If an object is provided, uses the same structure as a Pattern (see: [[Patterns|Reference#patterns]]).
However, subpatterns cannot have an `id` or `params`

#### Examples

```jsonc
// Fire a series of circle patterns
[
	{"pattern": {"id": "circle", "repeat": 36, "do": [
		{"fire": {"angle": "LAST + 10"}}
	]}},

	{"pattern": {"repeat": 10, "do": [
		{"pattern": "circle"},
		{"wait": 30}
	]}}
]
```

### Color

Sets or interpolates the color of the bullet.

```jsonc
// interpolate
{"color": {"to": (expr), "in": (float|expr), "curve": (float|expr)}}

// set
{"color": (expr)}  // equivalent to {"angle": {"to": (float|expr), "in": 0, "curve": 1.0}}
```

| Key | Default Value | Description |
|---|---|---|
| `to` | required  | An expression that evaluates to a Color object in Godot e.g. `Color(1, 1, 1)`.
| `in` | `0` | The amount of frames to interpolate the to the target value. If 0, sets the value immediately.
| `curve` | `1.0` | The curve to use for the interpolation. A value of 1.0 is linear. Uses the ease() function in Godot, see [this image](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/ease_cheatsheet.png) for a visual of different curves.

### Shape

Sets the visual shape of the bullet.

```jsonc
{"shape": (int)}
```

| Key | Default Value | Description |
|---|---|---|
| `shape` | required | An integer corresponding to which shape to use. Can be one of: 0 (small), 1 (medium), 2 (large), 3 (bar).

When using the bar shape, the shape will point in the direction the bullet is moving.