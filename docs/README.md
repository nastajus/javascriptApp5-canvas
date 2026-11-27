# Linear Regression Plotter

[Learning guide](LEARNING.md) · [Animated demo](#demo)

<img src="https://raw.githubusercontent.com/nastajus/javascriptApp5-canvas/master/docs/img1.png" width="350" /> <img src="https://raw.githubusercontent.com/nastajus/javascriptApp5-canvas/master/docs/img2.png" width="350" />

### Purpose:

Inspired by the Andrew Ng's [Machine Learning](https://www.coursera.org/learn/machine-learning/) online course, I made my own [linear regression](https://en.wikipedia.org/wiki/Linear_regression) plotter in vanilla JavaScript in ECMA6. The library [mathjs](http://mathjs.org/) was added but hasn't been used. Suffice it to say I learned plenty through this project of how JavaScript works and how mathematics works.

[//]: # "Comment:  this subsection targets math people or is meant to show off, but I worry it intimidates the layman... 
So I have mixed deires to push away from top of page... hmm... Choosing to leave for the time being." 

##### Next Steps:
If continued, the project will add support especially contour plots, and gradient descent, and ancillarily any dataset scale, n dimensions of data, and selecting dimension shown.

### What works

- Start with sample points, left-click the regression canvas to add a point, and right-click near a point to remove it.
- Adjust the intercept and slope with the weight controls. Watch the hypothesis line, vertical residuals and displayed sum of squared errors change.
- Pan and zoom the regression canvas with the axis controls.

### Current limitations

- The weights are adjusted by hand. The gradient descent prototype has an indexing error, and the contour canvas only draws a reference grid.
- The plot shows one input dimension at a time, with a fixed data scale and a built-in sample dataset. The point list’s selection does not filter the plot.
- Point edits redraw the graph but leave the displayed cost stale until a full refresh through a weight control. Removing a point also leaves its old list entry behind.

### Demo

![Browser recording showing a slope change, point insertion and deletion, zoom, and pan](demo.gif)

### Possible project names

- **Canvas Regression Lab** fits the manual experiments with slope, intercept and error.
- **Fit the Line** emphasizes the central interaction.
- **Linear Regression Plotter** keeps the existing title and is the clearest description.

### Setup

Download or clone the repo and open [index.html](../index.html) in a browser. No build step is required.

### A Taste Of The Code:
The course uses this formula for the cost `J`, which aggregates squared prediction errors across the dataset.

[//]: # "Comment equation in Latex:   J(\theta_0, \theta_1)=\frac{1}{2m}\sum_{i=1}^{m} (\hat{y}_i - y_i)^{2}=\frac{1}{2m}\sum_{i=1}^{m} (h_\theta(x_i) - y_i)_{i}^{2}"
[//]: # "Comment equation in remote-rendering failed ![equation](http://www.sciweavers.org/tex2img.php?eq=J%28%5Ctheta_0%2C%20%5Ctheta_1%29%3D%5Cfrac%7B1%7D%7B2m%7D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%20%28%5Chat%7By%7D_i%20-%20y_i%29%5E%7B2%7D%3D%5Cfrac%7B1%7D%7B2m%7D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%20%28h_%5Ctheta%28x_i%29%20-%20y_i%29_%7Bi%7D%5E%7B2%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=)"
[//]: # "Comment stack overflow how to post ... https://stackoverflow.com/questions/11256433/how-to-show-math-equations-in-general-githubs-markdownnot-githubs-blog"
![equation](https://raw.githubusercontent.com/nastajus/javascriptApp5-canvas/master/docs/equation-costing-function.png)

The JavaScript function [EvaluateY](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/ComplexLine.js#L34-L47) computes a single prediction for that calculation. [Model.Cost](https://github.com/nastajus/javascriptApp5-canvas/blob/195d55afc44fe3338f00f5b10c6de2e1d2813994/js/Model.js#L40-L56) sums the squared residuals and omits the course formula’s `1/(2m)` factor.

```javascript 1.7
    /**
     * Evaluate y over all dimensions of x.  e.g. y = x_0 * θ_0 + x_1 * θ_1 + ... + x_n * θ_n
     *
     * @param xs Array of x values
     * @returns {number} Value of y on line at given xs(x_0, x_1, x_2 ... x_n)
     */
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

Which can begin a detailed conversation of differences applying the math-world to the js-world.
