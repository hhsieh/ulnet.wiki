Generate the x, y coordinates of 100 nodes    
  
    set.seed(5)
    x_cord <- rnorm(100) * 100
    y_cord <- rnorm(100) * 100
    data <- data.frame(x_cord,y_cord)

Visualize the nodes on a 2-D plane

    plot(data)
