# Introduction

I wanted to make a filter function through a dropdown menu. In the dropdown menu the user can select a type of smoking tool he or she wants to see. When a type is selected, this is the only one that gets shown in the chart.

## Table of contents

* ### [_Implementation_](#Implementation)
* ### [_Reaching the same thing with update, enter and removen_](#Reaching_the_same_thing_with_update,_enter_and_remove)
* ### [_After chazz helped me out_](#After_chazz_helped_me_out)
* ### [_My version_](#My_version)

# Implementation

I started out with all my code in my d3 on change function: 
src: https://stackoverflow.com/questions/52119854/d3-javascript-filter-data-according-to-input
```javascript


        //source: https://stackoverflow.com/questions/52119854/d3-javascript-filter-data-according-to-input
        d3.select("#selectButton").on("change", function(){
            let dataFilter = result.filter(d => {return d.type == this.value})
            
            console.log(dataFilter)
            
            //unfiltered circles
            g.selectAll('circle')
            .remove()
            g.selectAll('circle').data(dataFilter)
            .enter()
            .append('circle')
              .attr('cy', d => yScale(yValue(d)))
              .attr('cx', d => xScale(xValue(d)))
              .attr('r', 15)
              .style('fill', d => { return color(d.type) } )
              .on("mousemove", function(d){
                  tooltip
                    .style("left", d3.event.pageX - 50 + "px")
                    .style("top", d3.event.pageY - 70 + "px")
                    .style("display", "inline-block")
                    .html((d.origin) + "<br>" +d.type +": " + (d.amount));
              })
              .on("mouseout", function(d){ tooltip.style("display", "none");})
              .transition().duration(1000).style("opacity", 1)
    
        })

```

After reaching my code with this code i realised this wasn't the correct update pattern as specified by D3. The thing that was happening now is that the whole chart gets removed and reloaded with the filtered data.

# Reaching the same thing with update, enter and remove

As i didn't really know where to start i started out by watching [Curran's tutorial on the general update pattern](https://www.youtube.com/watch?v=IyIAR65G-GQ). I started out by making a seperate function called selectionChanged which i got from [Laurens' example](). I put the filter function inside the function. 

```javascript

        function selectionChanged() {
            let dataFilter = result.filter(d => {return d.type == this.value})

            //console.log('Data word veranderd naar: ', this.value)
            console.log('DataFilter: ', dataFilter)

            let circles = d3.select('svg').selectAll('circle')

            circles.data(circles).exit().remove()

            circle
            .data(dataFilter)
            .enter()
                .append('circle')
                    .attr('cy', d => yScale(yValue(d)))
                    .attr('cx', d => xScale(xValue(d)))
                    .attr('r', 15)
                    .style('fill', d => {return color(d.type)})

        }
```

As a lot of things i tried didn't work, i was happy that this piece of code worked. Nevertheless this also wasn't making use of the update pattern. because it was just removing all circles and appending new ones much like the code i had in the on change function first. So i tried rewriting the code this way: 

```javascript

        function selectionChanged() {
            let dataFilter = result.filter(d => {return d.type == this.value})

            //console.log('Data word veranderd naar: ', this.value)
            console.log('DataFilter: ', dataFilter)

            let circles = d3.select('svg').selectAll('circle')

            circles.data(dataFilter).exit().remove()

            circle
            .data(dataFilter)
            .enter()
                .append('circle')
                    .attr('cy', d => yScale(yValue(d)))
                    .attr('cx', d => xScale(xValue(d)))
                    .attr('r', 15)
                    .style('fill', d => {return color(d.type)})

        }
```

For some reason this didn't work either. My function was filtering the right data but wasn't showing the right circles on the graph: 
![wrongcircles](https://i.imgur.com/hKgdntU.png)
After struggling with this issue for a day and asking Robert and Eyob for help (without succes) i was left beyond frustrated. I did not get why it wasn't working the way i expected it to work. The next day i asked Chazz for some help.

# After chazz helped me out

Chazz and i found out that in order to check which circles needed to get updated and which circles needed to be removed we had to put the new circles with the filtered data in a variable like so:

```javascript
const circle = g.selectAll('circle').data(dataFilter)
```

He took this piece of code out of his own program and we made it work:
```javascript
            circle.join(
                enter => {                   
                    enter.append("circle")
                    .attr('cy', d => yScale(yValue(d)))
                    .attr('cx', d => xScale(xValue(d)))
                    .attr('r', 15)
                    .classed('classnaam', true)
                    .style('fill', d => { return color(d.type) } )
                    .on("mousemove", function(d){
                        tooltip
                        .style("left", d3.event.pageX - 50 + "px")
                        .style("top", d3.event.pageY - 80 + "px")
                        .style("display", "inline-block")
                        .html((d.origin) + "<br>" +d.type +": " + (d.amount));
                        })
                        .on("mouseout", function(){ tooltip.style("display", "none");})
                },
                update => {
                    console.log(update)
                    update
                    .attr('cy', d => yScale(yValue(d)))
                    .attr('cx', d => xScale(xValue(d)))
                    .attr('r', 15)
                    .style('fill', d => { return color(d.type) } )
                }
            )

            circles.select('circle')
                .attr('cy', d => yScale(yValue(d)))
                .attr('cx', d => xScale(xValue(d)))
                .attr('r', 15)
                .style('fill', d => {return color(d.type)})
            
            circle
            .data(dataFilter)
            .enter()
                .select('circle')
                    .attr('cy', d => yScale(yValue(d)))
                    .attr('cx', d => xScale(xValue(d)))
                    .attr('r', 15)
                    .style('fill', d => {return color(d.type)})
```

# My version
After Chazz helped me out i rewrote the function in the D3 update way: 

```javascript

        function selectionChanged() {
            
            let dataFilter = result.filter(d => {
                if(this.value == 'toon alles'){
                    return d.type
                }
                else return d.type == this.value})

            // g = append("g").attr(etc)
        
            const circle = g.selectAll('circle').data(dataFilter)

            circle.enter()
            .append("circle")
                    .attr('cy', d => yScale(yValue(d)))
                    .attr('cx', d => xScale(xValue(d)))
                    .attr('r', 15)
                    .classed('classnaam', true)
                    .style('fill', d => { return color(d.type) } )
                    .on("mousemove", function(d){
                        tooltip
                        .style("left", d3.event.pageX - 50 + "px")
                        .style("top", d3.event.pageY - 80 + "px")
                        .style("display", "inline-block")
                        .html((d.origin) + "<br>" +d.type +": " + (d.amount));
                        })
                        .on("mouseout", function(){ tooltip.style("display", "none");})
                    
            
            circle.attr('cy', d => yScale(yValue(d)))
            .attr('cx', d => xScale(xValue(d)))
            .attr('r', 15)
            .style('fill', d => { return color(d.type) } )
            //.transition().duration(300).style('opacity', 1)
            
            //remove unnecesary circles
            circle.exit().remove()
        
        }

```
The function now checks which value is selected, if toon alles is selected it returns every object which has a type. Otherwise it checks which type matches the user selection and returns these objects in a variable called filterData. Once this is done the enter function is called on the selection that's been made with filterData. The enter function binds the filtered data to the circles. If they don't exist yet they get appended, than exit checks which circles can be re-used and keeps these circles on the chart. The unnecessary circles are removed.

```javascript
d3.select("#selectButton").on("change", selectionChanged)
```