# Welcome to the ulnet wiki!

## Generate networks within a polygon plot
Two functions, **recnet** and **recnet_exp**, are available to generate networks within a polygon plot. 

**recnet** generates a network based on user-defined threshold distance _d_. That is, if the distance between two nodes are smaller than _d_, there is a link between the two nodes. Otherwise, there is no link.

**recnet_exp** generates a network based on user-defined distance _d_ and an exponential function parameter _lambda_. That is, the probability of having an edge between two nodes is a negative exponential function of distance. Nodes closer to each other are more likely linked than nodes farther away from each other. _lambda_ regulates the shape of the negative exponential function.      

To use **recnet** to generate a network, the user needs to specify the threshold distance _d_ and the x, y coordinates of the polygon plot. Four values need to be given: _xmin_, _xmax_, _ymin_ and _ymax_.  

To use **recnet_exp** to generate a network, the user needs to specify _d_, _lambda_, and plot boundaries, _xmin_, _xmax_, _ymin_ and _ymax_.

## Generate networks with no plot boundaries
Two functions, **nb** and **nb_exp**, are available to generate networks with no plot boundaries.

**nb** generates a network based on user-defined threshold distance _d_. 

**nb_exp** generates a network based on a negative exponential function of distance. To use this function, the user needs to specify both parameters _d_ and _lambda_.

