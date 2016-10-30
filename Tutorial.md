##This tutorial is under construction

Generate the x, y coordinates of 100 nodes    
  
    set.seed(5)
    x_cord <- rnorm(100) * 100
    y_cord <- rnorm(100) * 100
    data <- data.frame(x_cord,y_cord)

Visualize the nodes on a 2-D plane

    plot(data, main = "100 nodes in a rectangular plot", ylab = "Y-coordinate", xlab = "X-coordinate", xlim = c(-240, 240), ylim = c(-270, 270))

```{r, fig.show='hold'}
plot(data, main = "100 nodes in a rectangular plot", ylab = "Y-coordinate", xlab = "X-coordinate", xlim = c(-240,240), ylim = c(240,240))
```