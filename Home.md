## Dragging D3 selection in React

Here is the [link](https://github.com/d3/d3-drag) for the D3-drag API.

A few basics: 
- d3.drag() - creates a new drag behaviour. The returned behaviour, drag, is both an object and a function, and is typically applied to selected element via **selection.call**

- selection.call(function[,arguments...]) - invokes the specified function exactly once, passing in this selection along with any optional arguments. Returns this selection. This is equivalent to invoking the function by hand but facilitates method chaining.

In this project, 

```javascript
drag = d3.drag()
```

- **drag.on(typenames,[listener])** - If listener is specified, sets the event listener for the specified typenames and returns the drag behaviour. When a specified event is dispatched, each listener will be invoked with the same context and arguments as *selection.on* listeners: the current datum *d* and index *i*, with **this** context as the current DOM element.

The *typenames* is a string containing one or more *typename* separated by whitespace. Each _typename_ is a _type_ and a _name_: the name allows multiple listeners to be registered for the same _type_. The _type_ **must** be one of the following:
* __start__ - after a new pointer becomes active
* __drag__ - after an active pointer moves
* __end__ - after an active pointer becomes inactive

```javascript
dragstarted = d => {
  d3
    .select(this)
    .raise()
    .classed("active", true)
}

drag  
  .on('start',this.dragstarted)
  .on('drag',this.dragged)
  .on('end', this.dragended)
```
In the code above we specify __listener__ **dragstarted** for the typename event **start**

However, **none if it will work** in React if you are trying to access **this** object inside a Class component using an arrow function. In other words, you won't be able to use d3.select(this), as arrow function expression does not have its own **this** and instead it access the Class component's **this**.

```javascript
function dragged(d) {
  d3
    .select(this)
    .attr("cx", (d.x = d3.event.x))
    .attr("cy", (d.y = d3.event.y));
 }

function dragended(d) {
  d3.select(this).classed("active", false);
 }
```

At the end, a few words on **.raise()** and **.classed("active", true)**

- selection.raise() - Re-inserts each selected element, in order, as the last child of its parent. It looks like that the dragging works fine even if I comment out that line. 





