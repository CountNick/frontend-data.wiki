# Introduction

I wanted to make a filter function through a dropdown menu. In the dropdown menu the user can select a type of smoking tool he or she wants to see. When a type is selected, this is the only one that gets shown in the chart.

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

As i didn't really know where to start istarted out by watching [Curran's tutorial on the general update pattern](https://www.youtube.com/watch?v=IyIAR65G-GQ). I started out by making a seperate function called selectionChanged which i got from [Laurens' example](). I put the filter function inside the function. 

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

# After chazz helped me out:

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

```javascript
d3.select("#selectButton").on("change", selectionChanged)
```