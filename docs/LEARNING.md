# Revisiting the Linear Regression Plotter

[Back to the project README](README.md)

I built this plotter in 2017 while studying Andrew Ng’s machine learning course. I’m using it now to practice explaining choices I made then and making similar choices in a fresh problem. The commits show what I tried. Being able to predict the behavior or rebuild the idea from scratch is a separate test.

## Contents

1. [Prototype methods and object identity](#1-prototype-methods-and-object-identity)
2. [Closures and private state](#2-closures-and-private-state)
3. [Callbacks and inversion of control](#3-callbacks-and-inversion-of-control)
4. [MVC and responsibility boundaries](#4-mvc-and-responsibility-boundaries)
5. [Coordinate transformations](#5-coordinate-transformations)
6. [Features, weights, predictions and cost](#6-features-weights-predictions-and-cost)
7. [Rule of Three and abstraction judgment](#7-rule-of-three-and-abstraction-judgment)
8. [Review checklist](#review-checklist)

## Where the changes came from

The historical snapshot contains 79 commits, dated July 2 through September 7 in the recorded author time zones. Git records Ian Nastajus as author and committer on 78 and Dante Camarena as author and committer on one. Dante and I pair-programmed. Git establishes attribution at the commit level, and it leaves individual ideas and keystrokes open. [Dante’s July 4 commit, “Click to add point Pt.1”](https://github.com/nastajus/javascriptApp5-canvas/commit/224385971de24cd4b2477ea93244ba1d9990da6d)

Dante’s commit uses `const`, `let` and arrow syntax, wires mouse-up to `onClick` and separates canvas setup, building and rendering. The click handler already converts local pixels to data units, appends a point and redraws. Its roadmap connects that interaction to parameter controls. [Early point insertion](https://github.com/nastajus/javascriptApp5-canvas/blob/224385971de24cd4b2477ea93244ba1d9990da6d/js/main.js#L322-L328)

[js/main.js, lines 42–50](https://github.com/nastajus/javascriptApp5-canvas/blob/224385971de24cd4b2477ea93244ba1d9990da6d/js/main.js#L42-L50) · [js/main.js, lines 330–341](https://github.com/nastajus/javascriptApp5-canvas/blob/224385971de24cd4b2477ea93244ba1d9990da6d/js/main.js#L330-L341)

```js
function initCanvas() {
    canvas.width = CANVAS_WIDTH;
    canvas.height = CANVAS_HEIGHT;
    context = canvas.getContext("2d");
    canvas.oncontextmenu = (e) => e.preventDefault();
    //canvas.onclick = onClick;
    canvas.onmouseup = onClick;

}
// … omitted lines …
    //tasks
    /*
    - make a pixels to ___ conversion function
    - add points (lclick)
    - delete points (rclick)
    - 2 html sliders(b0, b1) to control the (line).
    - add a second canvas to plot b0, b1
    - move axes to show negatives plz (at least some way to scale)
    - as you modify b0,b1 (with a button), plot a point a point on the second canvas
        where it's color represents the total error (lerp).
            (ties nicely into gradient descent as is).
     */
```

Subsequent commits implement point insertion and deletion, button-based parameter controls, negative axes and a second canvas. The error-colored contour plot remained on the roadmap. The excerpt links below pin a commit and range so the examples can still be read after the working files change. Comments saying “omitted” mark gaps in excerpts.

## 1. Prototype methods and object identity

*Archive selection K45*

When several objects need the same operation, put the behavior somewhere their property lookups can share. In JavaScript, `new Point(...)` creates an instance linked to `Point.prototype`. `Point` is the constructor function that initializes the instance. The prototype is a separate object that supplies properties the instance doesn’t own.

### What I did in 2017

The July 4 version assigned `setString` to the prototype inside the constructor. On July 9 I moved the assignment outside the constructor, alongside similar changes to `Line` and `ErrorLine`. [July 9 refactor diff](https://github.com/nastajus/javascriptApp5-canvas/commit/ae239326b3c420754554d56c2c75ced6f4315ead)

**Before**

[js/main.js, lines 15–17](https://github.com/nastajus/javascriptApp5-canvas/blob/224385971de24cd4b2477ea93244ba1d9990da6d/js/main.js#L15-L17) · [js/main.js, lines 31–33](https://github.com/nastajus/javascriptApp5-canvas/blob/224385971de24cd4b2477ea93244ba1d9990da6d/js/main.js#L31-L33) · [js/main.js, line 40](https://github.com/nastajus/javascriptApp5-canvas/blob/224385971de24cd4b2477ea93244ba1d9990da6d/js/main.js#L40)

```js
function Point (x, y) {
    this.x = x;
    this.y = y;
// … omitted lines …
    Point.prototype.setString = function (customString) {
        this.customString = customString;
    };
// … omitted lines …
}
```

**After**

[js/main.js, lines 15–17](https://github.com/nastajus/javascriptApp5-canvas/blob/ae239326b3c420754554d56c2c75ced6f4315ead/js/main.js#L15-L17) · [js/main.js, lines 22–25](https://github.com/nastajus/javascriptApp5-canvas/blob/ae239326b3c420754554d56c2c75ced6f4315ead/js/main.js#L22-L25) · [js/main.js, lines 32–34](https://github.com/nastajus/javascriptApp5-canvas/blob/ae239326b3c420754554d56c2c75ced6f4315ead/js/main.js#L32-L34)

```js
function Point (x, y) {
    this.x = x;
    this.y = y;
// … omitted lines …
    this.customString;
    this.textOffsetX = CANVAS_TEXT_OFFSET_COORD;
    this.textOffsetY = CANVAS_TEXT_OFFSET_COORD;
}
// … omitted lines …
Point.prototype.setString = function (customString) {
    this.customString = customString;
};
```

### How it works

In the July 4 version, constructing `a` evaluates a new function and writes it into the shared prototype slot. Constructing `b` evaluates a second function and overwrites that same slot. Both instances still link to one prototype. A later `a.setString("A")` resolves the current function there and invokes it with `this` set to `a`. The body writes `a.customString`. Moving the assignment outside means loading the script creates the method once, and later calls to `new Point` only initialize instance data.

![Two construction events overwrite one prototype slot before the refactor. Afterward both points resolve to the function assigned once.](diagrams/prototype-sharing.svg)

The identity check must save the first function before constructing the second point. This illustrative probe can be run after loading either historical version.

```js
const a = new Point(1, 2);
const first = a.setString;
const b = new Point(3, 4);

console.log(first === b.setString); // before: false, after: true
console.log(a.setString === b.setString); // true in both versions
```

### Recognize it next time

If a method only needs the object it’s called on, a prototype method (including an ordinary modern JavaScript class method) is a natural choice. If an operation needs access to a constructor-local binding, an own function that closes over that binding can make sense. An instance closure gives each instance its own function identity and retained environment. Use that trade-off deliberately. A detached call such as `const set = a.setString; set("A")` loses the original receiver. Share the implementation and check how callers invoke it.

### Try it myself

Why do both lookups match after constructing `b` in the old version? Build a `Playlist` type with a shared `rename` method. Use two instances and show that renaming one leaves the other alone. Then move the prototype assignment into the constructor and show which identity comparison changes.

<details>
<summary>Worked solution</summary>

```js
function Playlist(title) {
    this.title = title;
}
Playlist.prototype.rename = function (title) {
    this.title = title;
};

const morning = new Playlist("Morning");
const firstRename = morning.rename;
const evening = new Playlist("Evening");
morning.rename("Commute");

console.log(morning.title, evening.title); // Commute, Evening
console.log(firstRename === evening.rename); // true
```

Moving the assignment inside changes the last comparison to `false` because `firstRename` still holds the first function object. Both fresh lookups after the second construction find the same replacement slot. The name update belongs to the receiver in either case.

</details>

## 2. Closures and private state

*Archive selection K46, part A*

Sometimes callers should see a small set of operations and the object should control how its state changes. A **closure** is a function together with access to the bindings in the scope where it was defined. A binding is the storage associated with a variable name, so a getter sees the current value even after a setter changes it.

### What I did in 2017

The July controller work introduced the control row and the July 22 split moved it into its own file. The final `FeatureControl` constructor clones a DOM template, initializes `let value = 0` and exposes two functions that read or update that binding. In August, `Graph` used the same pattern to protect a zoom factor used as a divisor. [July 22 source split](https://github.com/nastajus/javascriptApp5-canvas/commit/ed770605c264ee8a36390169f6a11592aa415677) · [August 15 zoom change](https://github.com/nastajus/javascriptApp5-canvas/commit/9c93878d17c392ea8b320654b692f1e2de4b95ee)

[js/FeatureControl.js, lines 39–44](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/FeatureControl.js#L39-L44) · [js/FeatureControl.js, lines 90–95](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/FeatureControl.js#L90-L95) · [js/FeatureControl.js, lines 111–112](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/FeatureControl.js#L111-L112)

```js
    this.GetValue = () => value;
    this.SetValue = (newValue) => {
        let parsedValue = parseFloat(newValue);
        value = (isNaN(parsedValue) ? value : parsedValue);
        textbox.value = round(value, 2);
    };
// … omitted lines …

    let template = document.querySelector("#" + id).content;
    this.element = document.importNode(template, true);
    let value = 0;
    let dimension;
    let mathFunction;
// … omitted lines …
    let textbox = this.element.querySelector(".control-textbox");

```

[js/Graph.js, lines 26–27](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Graph.js#L26-L27) · [js/Graph.js, lines 585–595](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Graph.js#L585-L595)

```js
    this.planeOriginToCanvasOriginShift = (!planeOriginToCanvasOriginShift? {x: 0, y: 0} : planeOriginToCanvasOriginShift);
    let zoomFactor = 1;
// … omitted lines …
    this.SetZoomFactor = (newZoomFactor) => {
        if (newZoomFactor === 0) {
            console.log("Zoom factor not permitted to equal 0. Returning previous zoom factor of : " + zoomFactor);
            return zoomFactor;
        }
        zoomFactor = newZoomFactor;
        return newZoomFactor;
    };
    this.GetZoomFactor = () => {
        return zoomFactor;
    };
```

### How it works

Each call to `new FeatureControl` gets fresh bindings for `value` and `textbox`. The getter and setter keep access after construction returns. The DOM handlers can reach the same state through those functions. `control.value` would be a separate property and setting it would have no effect on `GetValue()`. With a public `this.value` backing field, callers could bypass the setter directly. A modern class could use `#value` with prototype methods while preserving the controlled access.

![Each control’s public methods reach its own retained value binding.](diagrams/closure-state.svg)

### Recognize it next time

When a change must keep two representations in sync, such as a quantity and its textbox, provide a single update path. When a variable has a rule that must always hold, such as a positive finite scale, enforce the rule at that path. That rule is an **invariant**. Here `parseFloat("3cups")` returns 3 and `parseFloat("Infinity")` returns infinity. The setter rejects `NaN` and formats the textbox but retains the unrounded value. The zoom setter rejects strict numeric zero and still accepts negative or nonfinite values. The closure gives the setter control over the backing variable. Validation still has to be implemented.

### Try it myself

Why can two getters created from the same constructor return different values? Implement a counter with a maximum chosen at construction. Provide a getter and an increment operation, and demonstrate two independent counters.

<details>
<summary>Worked solution</summary>

```js
function BoundedCounter(max) {
    if (!Number.isSafeInteger(max) || max < 0) {
        throw new RangeError("Expected a nonnegative integer maximum");
    }
    let count = 0;
    this.get = () => count;
    this.increment = () => { count = Math.min(max, count + 1); };
}

const a = new BoundedCounter(1);
const b = new BoundedCounter(3);
a.increment();
a.increment();
console.log(a.get(), b.get()); // 1, 0
```

Each call retains its own `count` and `max`. Incrementing `a` twice exercises the upper bound. `b` still reads its own initial value.

</details>

## 3. Callbacks and inversion of control

*Archive selection K46, part B*

A callback is a function someone supplies for another piece of code to call. The component decides when something has changed. The component’s consumer decides what that change should do. Handing that choice over to the consumer is a small example of **inversion of control**.

### What I did in 2017

After the July control-row work, the final control exposes a single callback slot. The composition code fills it with the regression-specific operation. [July controller commit](https://github.com/nastajus/javascriptApp5-canvas/commit/0a948ed197311621834f61b4b5030d2569333a57)

[js/FeatureControl.js, lines 30–32](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/FeatureControl.js#L30-L32) · [js/FeatureControl.js, lines 115–132](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/FeatureControl.js#L115-L132) · [js/FeatureControl.js, lines 147–150](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/FeatureControl.js#L147-L150)

```js
    //external methods
    // Callback called when control changes
    this.OnControlChange = null;
// … omitted lines …
    const invokeChanged = () => {
        if (this.OnControlChange)
            this.OnControlChange();
    };

    const modifyValueBy = (delta) => {
        this.SetValue(this.GetValue() + delta);
        invokeChanged();
    };

    //init logic
    buttonDecrementSmall.onclick = () => modifyValueBy(-.1);
    buttonDecrementMedium.onclick = () => modifyValueBy(-1);
    buttonDecrementLarge.onclick = () => modifyValueBy(-10);

    buttonIncrementSmall.onclick = () => modifyValueBy(.1);
    buttonIncrementMedium.onclick = () => modifyValueBy(1);
    buttonIncrementLarge.onclick = () => modifyValueBy(10);
// … omitted lines …
    textbox.onchange = () => {
        this.SetValue(textbox.value);
        invokeChanged();
    };
```

[js/main.js, lines 281–289](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/main.js#L281-L289)

```js
    let i = model.numDimensions;

    control.OnControlChange = () => {
        //update the thetas in the ComplexLine
        model.thetas[i] = control.GetValue();
        //console.log(droplist.value);
        //control.SetMathFunction(droplist.value);
        renderCanvases();
    };
```

### How it works

Assignment stores a function without running it. On a later DOM click, the arrow handler calls `modifyValueBy` with its step. The setter changes the private value and textbox, then `invokeChanged` checks for a handler and calls it. The handler’s closure remembers the particular `i` created by that invocation of `addFeatureControl`. The supplied handler updates that one theta and calls `renderCanvases` on the same call stack. The browser delivers the click event later. The application callback itself runs synchronously inside that event handler.

![Registration supplies the callback from main.js. A click later runs the FeatureControl steps and crosses back into main.js.](diagrams/callback-flow.svg)

For comparison, an illustrative tightly coupled handler might contain `model.thetas[1] += 0.1; renderCanvases();` directly in the component. It would assume the regression model, an index and a redraw function. Passing a callback leaves those decisions at the call site. A C# delegate can carry a function in much the same way. This property holds one function and assigning a new one replaces the previous handler.

### Recognize it next time

Reach for a callback if two screens share an input widget and need different consequences for the same edit. A checkout counter might update an order total and a warehouse counter might update a pick list. Define what counts as a change, who owns the payload and when notification occurs. Here programmatic `SetValue` doesn’t notify. A UI handler can notify even when parsing leaves the value unchanged, and a truthy nonfunction in the slot would throw.

### Try it myself

Which line first transfers execution back to the application’s handler? Sketch one quantity control wired into a recipe scaler and a stock counter without changing the control.

<details>
<summary>Worked solution</summary>

`this.OnControlChange()` transfers execution to the function assigned by the consumer. One possible API supplies the new number to the callback, avoiding the extra getter call.

```js
function wireQuantity(input, onQuantityChange) {
    input.addEventListener("change", () => {
        const quantity = input.valueAsNumber;
        if (Number.isSafeInteger(quantity) && quantity >= 0) {
            onQuantityChange(quantity);
        }
    });
}

wireQuantity(servingsInput, quantity => recipe.scaleTo(quantity));
wireQuantity(stockInput, quantity => inventory.setQuantity(quantity));
```

On a valid change, only the callback attached to that input runs. Rendering or saving can be owned by the consumer.

</details>

## 4. MVC and responsibility boundaries

*Archive selection K47*

In a small interactive program there are three jobs worth distinguishing. The rules and data belong to the **model**. Turning state into something visible belongs to the **view**. Interpreting user actions belongs to the **controller**. Model–view–controller (MVC) gives those roles names. You can check the boundaries by following who needs to change when a rule, input device or display changes.

### What I did in 2017

The July code moved drawing into `Graph` and the construction of sample data and hypotheses into `Model`. The final source labels `Model`, `Graph` and `FeatureControl` with their MVC roles. `AxesControlPair` carries a View label and also binds input. In August I moved render policy out of `Graph`, then connected each instance’s `Render` function in `initGraphs`. [Drawing and model migration](https://github.com/nastajus/javascriptApp5-canvas/commit/10a871b49b9601a753b1c2a6e94d32df84438f79) · [Render policy moved](https://github.com/nastajus/javascriptApp5-canvas/commit/84659064d713bc954a6a6c425e680c4ffc79fa08) · [Render introduced](https://github.com/nastajus/javascriptApp5-canvas/commit/0a6a488598dee6987f63997a26dfdcd5396a9a97)

[js/Model.js, lines 8–22](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Model.js#L8-L22) · [js/Model.js, lines 30–33](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Model.js#L30-L33)

```js
/**
 * MVC = Model
 */
function Model(numDimensions) {

    this.numDimensions = 0; //!numDimensions? 2 : numDimensions;
    this.dataSets = [];
    this.activeFeatureLabels = [];
    this.activeDataPoints = [];
    this.activeDataSet = {};
    this.hypothesisLine = {};
    this.derivativePoints = [];
    this.thetas = new Array(this.numDimensions);

    PLANE_TO_MODEL_RATIO = {x: CANVAS_SCALE, y: CANVAS_SCALE};
// … omitted lines …
    this.CalculateShadowPoint = (point) => {
        const y = this.hypothesisLine.EvaluateY(point.xs);
        return new DataPoint(point.xs, y);
    };
```
[js/Graph.js, lines 8–16](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Graph.js#L8-L16)

```js
/**
 * MVC = View
 *
 * @param canvasId
 * @param graphType
 * @param planeOriginToCanvasOriginShift
 * @param getDataPointsCallback
 */
function Graph(canvasId, graphType, planeOriginToCanvasOriginShift, getDataPointsCallback) {
```
[js/FeatureControl.js, lines 20–25](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/FeatureControl.js#L20-L25)

```js
/**
 * MVC = Controller
 *
 * @returns {FeatureControl}
 */
function FeatureControl(id, fullFeature) {
```
[js/AxesControlPair.js, lines 5–10](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/AxesControlPair.js#L5-L10)

```js
/**
 * MVC = View
 *
 * @returns {AxesControlPair}
 */
function AxesControlPair() {
```

[js/main.js, lines 26–30](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/main.js#L26-L30) · [js/main.js, lines 39–52](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/main.js#L39-L52) · [js/main.js, lines 56–63](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/main.js#L56-L63)

```js
function initGraphs() {
    graphs.regression = new Graph("canvas1", GRAPH_TYPES.REGRESSION, {x:40, y:200}, () => model.activeDataPoints);
    graphs.contour = new Graph("canvas2", GRAPH_TYPES.CONTOUR, null, () => model.derivativePoints);

    Graph.InitShownDimensions();
// … omitted lines …
    graphs.regression.Render = () => {
        graphs.regression.context.clearRect(0, 0, graphs.regression.canvas.width, graphs.regression.canvas.height);
        graphs.regression.drawReferencePoints("lightgray", false);
        graphs.regression.drawDataPoints(model.activeDataSet.dataPoints, 1, ["darkred", "forestgreen"], true);
        graphs.regression.drawAxisLine("x");
        graphs.regression.drawAxisLine("y");
        graphs.regression.drawAxisScale({x: CANVAS_SCALE, y: CANVAS_SCALE});
        graphs.regression.drawHighlightPoints(graphs.regression.highlightPoints);
        graphs.regression.drawComplexLine(model.hypothesisLine, 1, "black");
    };

    graphs.contour.Render = () => {
        graphs.contour.drawReferencePoints("lightgray", false);
    };
// … omitted lines …
function renderCanvases() {

    graphs.regression.Render();
    graphs.contour.Render();

    let costNode = document.querySelector("#cost");
    costNode.textContent = round(model.Cost(), 0);

```

### How it works

A weight button runs the callback wired in lesson 3. `main.js` updates the model and requests both graphs to render, then updates the cost readout. The regression callback draws observed points and predictions with residual lines, axes and the hypothesis, using shared drawing primitives. The contour callback only draws reference points. If `Graph` itself assumed every canvas needed residuals, adding a graph with a different job would force changes to that common drawing object.

![FeatureControl notifies main.js. The wiring updates Model and tells Graph to render. Some drawing still reads the global model.](diagrams/mvc-architecture.svg)

![main.js assigns two Render functions. renderCanvases invokes both, each with a different drawing sequence.](diagrams/render-callbacks.svg)

A passed-in model such as `new ComplexLine(model)` and the point getters supplied to `Graph` are examples of providing dependencies from outside. That lets a caller choose what an object reads. Some paths still reach for the global `model`, including residual drawing and `Model.RemovePoint`. State changes also require explicit redraw calls. There is no model notification mechanism, and the contour callback is incomplete. Moving files helps readers find code. The actual dependencies determine which parts can change independently. [Residual drawing and its global model reference](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Graph.js#L257-L275)

### Recognize it next time

Ask whether the rule would still matter in a command-line version. Calculating residuals would. Drawing them green wouldn’t. Ask whether changing a button into a keyboard shortcut should alter model rules. An inventory threshold belongs with inventory state, its red warning badge belongs with rendering, and translating a click into a decrement belongs with input handling.

### Try it myself

Who currently decides to redraw after a weight change? Design a reset action for the plotter, then sketch the same division for a timer.

<details>
<summary>Worked solution</summary>

`main.js` requests the redraw through the registered callback. For reset, the input handler translates a button click into a reset request. A model operation restores sample data and initial weights. The wiring syncs the controls and list and redraws from the new state. For a timer, the model owns duration and remaining time, a display formats the time, and button handlers ask the timer to start, pause or reset. Rendering can be invoked by the wiring after each input or tick.

</details>

## 5. Coordinate transformations

*Archive selection K17*

The same point can be measured relative to the page, the canvas edge, the graph origin or the units in the model. A coordinate transformation converts between those descriptions. Keeping the data in its own units allows panning or zooming without changing what was measured.

### What I did in 2017

The conversion commit is dated July 31 at 23:36 in its recorded offset (August 1 UTC). The final source handles page coordinates in the event code and zoom separately from the four graph converters. [Coordinate conversion commit](https://github.com/nastajus/javascriptApp5-canvas/commit/766fe4a45756f3d5ec2e0e305ca832883bfc6cab)

[js/main.js, lines 67–87](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/main.js#L67-L87)

```js
function onClickCanvas(e) {
    let element = graphs.regression.canvas; //for now just hard-code
    let graph = graphs.regression;
    let offsetX = 0, offsetY = 0;

    if (element.offsetParent) {
        do {
            offsetX += element.offsetLeft;
            offsetY += element.offsetTop;
        } while ((element = element.offsetParent));
    }

    let canvasCoordinates = {
        x: e.pageX - offsetX,
        y: e.pageY - offsetY
    };

    //console.log("canvasCoordinates: " + JSON.stringify(canvasCoordinates));

    canvasCoordinates = {x: canvasCoordinates.x / graph.GetZoomFactor(), y: canvasCoordinates.y / graph.GetZoomFactor()};

```
[js/Graph.js, lines 446–459](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Graph.js#L446-L459) · [js/Graph.js, lines 482–494](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Graph.js#L482-L494) · [js/Graph.js, lines 507–525](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Graph.js#L507-L525) · [js/Graph.js, lines 537–554](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Graph.js#L537-L554)

```js
    this.GetCanvasToPlane = (input, logThis) => {

        let planeCoordinates =  {
            x: input.x - this.planeOriginToCanvasOriginShift.x,
            y: CANVAS_HEIGHT - input.y - this.planeOriginToCanvasOriginShift.y
        };

        if (logThis){
            console.log("planeCoordinates: " + JSON.stringify(planeCoordinates));
        }

        return planeCoordinates;

    };
// … omitted lines …
    this.GetPlaneToCanvas = (input, logThis) => {

        let canvasCoordinates = {
            x: input.x + this.planeOriginToCanvasOriginShift.x,
            y: CANVAS_HEIGHT - input.y - this.planeOriginToCanvasOriginShift.y
        };

        if (logThis) {
            console.log("canvasCoordinates: " + JSON.stringify(canvasCoordinates));
        }

        return canvasCoordinates;
    };
// … omitted lines …
    this.GetPlaneToData = (planeCoordinates, graphDecimalsAccuracy, logThis) => {

        let dataPosition = {
            x: (planeCoordinates.x / PLANE_TO_MODEL_RATIO.x),
            y: (planeCoordinates.y / PLANE_TO_MODEL_RATIO.y)
        };

        dataPosition = (graphDecimalsAccuracy) ? {
            x: round(dataPosition.x, graphDecimalsAccuracy),
            y: round(dataPosition.y, graphDecimalsAccuracy)
        } : dataPosition;

        //Todo: enhance to display axis names
        if (logThis){
            console.log("dataPosition: " + JSON.stringify(dataPosition));
        }

        return dataPosition;
    };
// … omitted lines …
    this.GetDataToPlane = (dataCoordinates, graphDecimalsAccuracy, logThis) => {
        let planeCoordinates = {
            x: (dataCoordinates.x * PLANE_TO_MODEL_RATIO.x),
            y: (dataCoordinates.y * PLANE_TO_MODEL_RATIO.y)
        };

        planeCoordinates = (graphDecimalsAccuracy) ? {
            x: round(planeCoordinates.x, graphDecimalsAccuracy),
            y: round(planeCoordinates.y, graphDecimalsAccuracy)
        } : planeCoordinates;

        //Todo: enhance to display axis names
        if (logThis){
            console.log("planeCoordinates: " + JSON.stringify(planeCoordinates));
        }

        return planeCoordinates;
    };
```

### How it works

The page origin is at the top left and Y grows downward. Subtracting the canvas element’s page offsets gives local canvas pixels with the same Y direction. Undo zoom before translating into the plane. The plane’s origin is the graph’s zero, and its positive Y points up. Model units use 30 plane pixels per unit on both axes. The app rounds clicks to one decimal place.

![One page point becomes local canvas pixels, unzoomed canvas pixels, Y-up plane pixels and finally data units.](diagrams/coordinate-spaces.svg)

Take a 500-pixel canvas with the initial shift `(40, 200)`. For an illustrative page offset `(15, 37)` and zoom `2`, walk a click at page `(221, 521)` through the app.

| Stage | Calculation | Result |
| --- | --- | --- |
| Local pixels | `(221−15, 521−37)` | `(206, 484)` |
| Undo zoom | Divide both by 2 | `(103, 242)` |
| Plane | `(103−40, 500−242−200)` | `(63, 58)` |
| Data | Divide both by 30, round to tenths | `(2.1, 1.9)` |

Draw that stored point in reverse. Multiply by 30 for `(63, 57)`, convert to canvas `(103, 243)`, multiply by zoom for `(206, 486)` and add page offsets for `(221, 523)`. The two-pixel difference comes from rounding the data. Using the full `58/30` would recover the original page position. Numerical examples here are worked from the code.

### Recognize it next time

If a map marker drifts after zooming, or a game object can be selected only at one screen size, trace the units at the input and draw boundaries. Label intermediate values by coordinate space and test a round trip. Here mouse move skips division by zoom and still rounds its coordinates; its hit test can therefore target the wrong data position when zoomed. Mouse move also leaves its render call commented out. The offset walk assumes the canvas’s layout and pixel scale agree with event coordinates. [Mouse-move path](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/main.js#L116-L142)

### Try it myself

Why is the same Y expression used both ways? With the same offsets, shift and zoom, find the data point for page `(275, 457)`. Then move the graph origin 30 unzoomed pixels right and predict the new data point under that same click. Write inverse functions for an isolated chart and assert that they round-trip without quantization.

<details>
<summary>Worked solution</summary>

If `y′ = k − y`, then `y = k − y′`. Here `k` is `height − shift.y`. The click yields local `(260, 420)`, unzoomed `(130, 210)`, plane `(90, 90)` and data `(3, 3)`. Moving the origin right gives data `(2, 3)`.

```js
const origin = { x: 40, y: 300 };
const scale = 30;
const zoom = 2;
const toPixels = ({ x, y }) => ({
    x: (origin.x + x * scale) * zoom,
    y: (origin.y - y * scale) * zoom
});
const toData = ({ x, y }) => ({
    x: (x / zoom - origin.x) / scale,
    y: (origin.y - y / zoom) / scale
});
const result = toData(toPixels({ x: 3, y: 3 }));
console.assert(result.x === 3 && result.y === 3);
```

These helpers take local coordinates. Page offsets belong at the browser input boundary. For arbitrary floating-point inputs, compare with a tolerance.

</details>

## 6. Features, weights, predictions and cost

*Archive selection K48*

A feature is one input number. A weight says how much that input contributes to the predicted value. The scalar formula `b + mx` can be written as weights `[b, m]` multiplied pairwise with inputs `[1, x]` and then summed. This operation is a **dot product**. The constant feature `1` makes the bias `b` part of the same calculation.

### What I did in 2017

In July I moved from a scalar x to feature arrays. The final `EvaluateY` reads the current weights from the passed model. The shadow point keeps the observed point’s feature array and replaces its y with the prediction. [July vector transition](https://github.com/nastajus/javascriptApp5-canvas/commit/5518693e286de3a9319d22450eeaa97ffa467b80)

[js/ComplexLine.js, lines 34–47](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/ComplexLine.js#L34-L47)

```js
    this.EvaluateY = (xs) => {

        let smallerArrayLength = (model.thetas.length < xs.length) ? model.thetas.length : xs.length;

        let y = 0;

        for (let i = 0; i < smallerArrayLength; i++) {
            let x = xs[i];
            let θ = model.thetas[i];
            y += x * θ;
        }

        return y;
    };
```
[js/Model.js, lines 30–33](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Model.js#L30-L33) · [js/Model.js, lines 40–63](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Model.js#L40-L63) · [js/Model.js, lines 65–70](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Model.js#L65-L70)

```js
    this.CalculateShadowPoint = (point) => {
        const y = this.hypothesisLine.EvaluateY(point.xs);
        return new DataPoint(point.xs, y);
    };
// … omitted lines …
    this.Cost = () => {

        let cost = 0;

        //m = activeDataPoints.length
        for (let point of this.activeDataSet.dataPoints) {

            //shadow = hθ( point i )
            let shadow = this.CalculateShadowPoint(point);

            let errorSquared = Math.pow(shadow.y - point.y, 2);

            //Σ from i=1 to m
            cost += errorSquared;
        }
        return cost;
    };

    /**
     * Gradient Descent step
     */
    this.CostStep = () => {

    };
// … omitted lines …
    this.BuildSampleDataPoints = () => {
        let basicDataPoints = [];

        basicDataPoints.push(new DataPoint([1, 1, 0], 1));
        basicDataPoints.push(new DataPoint([1, 3, 0], 4));
        basicDataPoints.push(new DataPoint([1, 2, 0], 5));
```

### How it works

For observed y = 11, features `[1, 3, 2]` and weights `[2, 1, 2]`, the prediction is `2×1 + 1×3 + 2×2 = 9`. In the sign convention of `Model.Cost`, the residual is predicted minus observed, `−2`. Squaring gives 4. Cost sums those squared residuals over the dataset. A loss defined as `Σ(residual²)/(2m)` has the same minimizer for a fixed nonempty dataset, but a different numeric scale. The app rounds the displayed sum to an integer.

![Feature-weight products sum to 9. An observed value of 11 gives a residual of −2 and contributes 4 to the cost.](diagrams/weighted-prediction.svg)

### Recognize it next time

Use aligned feature and weight arrays when a prediction is a sum of independent weighted inputs, such as a shipping estimate with distance and package mass. Name or validate each slot so a reordered or missing input can’t silently change the calculation. The 2017 loop stops at the shorter length. The sample dataset has a trailing placeholder feature slot and starts with two weights, so truncation avoids reading past either array. It can also hide an unintended mismatch. The canvas still draws one input dimension.

The experimental `squared` feature uses `^`, JavaScript’s bitwise XOR, so `3 ^ 2` is 1. Exponentiation uses `**`. The gradient step prototype uses sample index `i` to index both the weights and feature slots instead of evaluating the whole prediction and accumulating the residual times feature `t`. With more points than weights, those lookups also produce `undefined` and can propagate `NaN`. The prototype logs its result and `CostStep` is empty. The commit records an August 7 local date (August 8 UTC). [Feature function](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/FeatureControl.js#L5-L8) · [Gradient prototype commit](https://github.com/nastajus/javascriptApp5-canvas/commit/b917c7cbd154da1fb8475984a32a384d5c0ac381) · [Gradient loop](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/ComplexLine.js#L49-L71)

### Try it myself

Which of prediction, residual and cost needs the observed y? Extend a simple delivery-time model to three inputs (distance, stops and packages) plus a bias. Calculate one prediction and residual, then include a second example and calculate the cost. Decide how you’ll handle a missing feature.

<details>
<summary>Worked solution</summary>

Prediction uses only features and weights. Residual and cost both need observations. With weights `[5, 2, 3, 0.5]` and features `[1, 4, 2, 6]`, the model predicts `5 + 8 + 6 + 3 = 22` minutes. If it took 25 minutes, the residual is `−3` and the squared contribution is 9. For `[1, 1, 1, 2]` with an observed 9, prediction is 11 and the squared contribution is 4. Total cost is 13. Reject a row of the wrong length and report which named feature is missing. If a missing value has a defined default, apply it before evaluation.

</details>

## 7. Rule of Three and abstraction judgment

*Archive selection K49*

When code repeats, a helper is useful if it captures a shared job. A first or second example can give too little evidence about which details are stable. The **Rule of Three** is a heuristic for checking additional examples before committing to an abstraction. Two callers with an obvious shared invariant can justify a helper. Three lookalike callers can still have different responsibilities.

### What I did in 2017

The axis-scale method originally calculated viewport corners inline. On August 15, “raw refactor into reusable corner function” extracted `GetCorner`. The follow-up, “infinite reference points added.”, described having to duplicate conversion code because of “multiple coordinate systems and needing a different output type at the end.” Git records the follow-up as authored August 15 and committed August 16. [Extraction diff](https://github.com/nastajus/javascriptApp5-canvas/commit/7fce297021f01551d531b19fd792df8120f05eb1) · [Follow-up diff and commit message](https://github.com/nastajus/javascriptApp5-canvas/commit/c0c25091989091d25b8be9118e94646886258d47)

**Before extraction, inside `drawAxisScale`**

[js/Graph.js, lines 221–224](https://github.com/nastajus/javascriptApp5-canvas/blob/9c93878d17c392ea8b320654b692f1e2de4b95ee/js/Graph.js#L221-L224) · [js/Graph.js, lines 231–238](https://github.com/nastajus/javascriptApp5-canvas/blob/9c93878d17c392ea8b320654b692f1e2de4b95ee/js/Graph.js#L231-L238)

```js
        let rawCanvasAxisEdgesTopLeft = {x: 0, y: 0};
        let rawCanvasAxisEdgesBottomRight = {x: CANVAS_WIDTH / zoomFactor, y: CANVAS_HEIGHT / zoomFactor};

        let rawDataTopLeftCorner = this.GetPlaneToData(this.GetCanvasToPlane(rawCanvasAxisEdgesTopLeft, false), null, false);
// … omitted lines …

        let nearestDataLeft = roundNearest(rawDataLeft, 1);
        let nearestDataRight = roundNearest(rawDataRight, 1);
        let nearestDataTop = roundNearest(rawDataTop, 1);
        let nearestDataBottom = roundNearest(rawDataBottom, 1);

        let nearestPlaneAxisEdgesTopLeft = this.GetDataToPlane({x: nearestDataLeft, y: nearestDataTop}, 0, false);
        let nearestPlaneAxisEdgesBottomRight = this.GetDataToPlane({x: nearestDataRight, y: nearestDataBottom}, 0, false);
```

**After extraction and follow-up, axis tick bounds and reference-grid bounds**

[js/Graph.js, lines 217–224](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Graph.js#L217-L224) · [js/Graph.js, lines 557–579](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Graph.js#L557-L579)

```js
    this.drawAxisScale = (intervalCanvasUnits) => {

        // Coordinate system conversions: Page > Canvas > Plane > Data

        let cornersPlaneTopLeft = this.GetCorner({x: 0, y: 0});
        let cornersPlaneBottomRight = this.GetCorner({x: CANVAS_WIDTH / zoomFactor, y: CANVAS_HEIGHT / zoomFactor});

        for (let x = cornersPlaneTopLeft.x; x < cornersPlaneBottomRight.x; x += intervalCanvasUnits.x) {
// … omitted lines …
    /**
     * Convert a "raw canvas corner" across coordinate systems to output "nearest plane corner"
     * Todo: Perhaps RE-INTEGRATE this GetCorner() code into drawAxisScale(). Only one usage at present.
     *
     * @param rawCanvasCorner
     * @returns {{x: number, y: number}} nearestPlaneCorner
     */
    this.GetCorner = (rawCanvasCorner) => {

        // Coordinate system conversions: Page > Canvas > Plane > Data

        let rawDataCorner = this.GetPlaneToData(this.GetCanvasToPlane(rawCanvasCorner, false), null, false);

        let rawDataEdgeHorizontal = rawDataCorner.x;
        let rawDataEdgeVertical = rawDataCorner.y;

        let nearestDataHorizontal = roundNearest(rawDataEdgeHorizontal, 1);
        let nearestDataVertical = roundNearest(rawDataEdgeVertical, 1);

        let nearestPlaneCorner = this.GetDataToPlane({x: nearestDataHorizontal, y: nearestDataVertical}, 0, false);

        return nearestPlaneCorner;
    };
```
[js/Graph.js, lines 391–395](https://github.com/nastajus/javascriptApp5-canvas/blob/c0c25091989091d25b8be9118e94646886258d47/js/Graph.js#L391-L395) · [js/Graph.js, lines 401–408](https://github.com/nastajus/javascriptApp5-canvas/blob/c0c25091989091d25b8be9118e94646886258d47/js/Graph.js#L401-L408)

```js
        let cornerCanvasTopLeft = {x: 0, y: 0};
        let cornerCanvasBottomRight = {x: CANVAS_WIDTH / zoomFactor, y: CANVAS_HEIGHT / zoomFactor};

        let rawDataCornerTopLeft = this.GetPlaneToData(this.GetCanvasToPlane(cornerCanvasTopLeft, false), null, false);
        let rawDataCornerBottomRight = this.GetPlaneToData(this.GetCanvasToPlane(cornerCanvasBottomRight, false), null, false);
// … omitted lines …

        let nearestDataLeft = roundNearest(rawDataEdgeLeft, 1);
        let nearestDataTop = roundNearest(rawDataEdgeTop, 1);
        let nearestDataRight = roundNearest(rawDataEdgeRight, 1);
        let nearestDataBottom = roundNearest(rawDataEdgeBottom, 1);

        let start = this.GetPlaneToCanvas(this.GetDataToPlane({x: nearestDataLeft, y: nearestDataTop}, 0, false), false);
        let end = this.GetPlaneToCanvas(this.GetDataToPlane({x: nearestDataRight, y: nearestDataBottom}, 0, false), false);
```

### How it works

Both paths start with viewport corners, convert to data and snap to unit boundaries. The tick loop needs plane coordinates so it can create lines around the axes, for example a tick from `(x, TICK_SIZE)` to `(x, −TICK_SIZE)`. The reference grid iterates over canvas coordinates, where Y grows down, and passes those coordinates to the point drawing function. Both return shapes are `{x, y}`, but the units and origin differ. The extracted helper returns a plane point and the grid code finishes with `GetPlaneToCanvas`. Git shows the helper retained in the axis-scale routine, with two calls for its two corners. The extraction diff shows calls from the axis routine. The follow-up shows the reference grid’s separate conversion.

![The axis and grid start similarly. The extracted helper returns a plane point. The final grid path continues to canvas pixels.](diagrams/rule-of-three.svg)

### Recognize it next time

Before extracting, name the expected inputs and outputs in domain terms. Ask whether a change to snapping, clipping or rounding would need to reach both callers. Sharing a helper can make a rule discoverable and fixes consistent. If its callers need different rounding or spaces, flags and output variants can couple changes for no lasting gain. Here the helper’s generic name hides the output space. Its surviving TODO questions whether it should be inlined. If both callers genuinely share the snapping rule, a narrower shared operation could return a snapped data position and each caller could convert it to the required space. The repository retains separate processing paths.

### Try it myself

Why are two `{x, y}` results insufficient evidence for one helper? A weather app formats temperatures for display and converts temperatures for an API payload. Decide what to share. Reconsider when an alert threshold importer arrives.

<details>
<summary>Worked solution</summary>

A pair of numbers can represent different spaces. Sharing a helper that returns one space creates the wrong contract for the other caller. In the weather app, share an explicit numeric unit conversion if the math and validation match. Keep rounding, locale formatting and API serialization in their callers. The threshold importer could reuse the numeric conversion while retaining its own validation for missing or invalid limits. A third use supports the numeric abstraction if it shares that contract.

</details>

## Review checklist

- Explain why two instances can resolve to the same prototype method even after one constructor overwrote it.
- Implement two objects with independent closure state and enforce an invariant through the setter.
- Wire a callback from a fresh consumer and trace when it runs and which bindings it retains.
- Assign model, rendering, input and wiring responsibilities in an unrelated UI.
- Convert points in both directions and predict what happens when the origin, scale or rounding changes.
- Calculate a weighted prediction, residual and sum of squared residuals without looking at the implementation.
- Decide whether to extract a helper based on the contract and the changes its callers are likely to share.

For a short review, read one excerpt, predict the execution, attempt the exercise independently, compare against the solution and revisit it later without the guide.
