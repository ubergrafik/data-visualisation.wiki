#Theory
How to make the thing move!

Gravity and Charge - in d3...
##Charge
Charge is specified to simulate mutual n-body forces among the particles. A negative value results in a mutual node repulsion while a positive value results in a mutual node attraction. The default value for charge is -30. Charge value can also be a function that will be evaluated for each node whenever the force simulation starts.

##Gravity
Gravity simulation in force layout is not designed to simulate physical gravity, which can be simulated using positive charge. Instead, it is implemented as a weak geometric constraint similar to a virtual spring connecting to each node from the center of the layout. The default gravitational strength is set to 0.1. As the nodes get further away from the center the gravitational strength gets stronger in linear proportion to the distance while near the center of the layout the gravitational strength is almost zero. Hence, gravity will always overcome repulsive charge at some point, therefore, preventing nodes from escaping the layout.

##Friction
Friction in D3 force layout does not represent a standard physical coefficient of friction, but it is rather implemented as a velocity decay. At each tick of the simulation particle, velocity is scaled down by a specified friction. Thus a value of 1 corresponds to a frictionless environment while a value of 0 freezes all particles in place since they lose their velocity immediately. Values outside the range of [0, 1] are not recommended since they might destabilize the layout.

#Practice
<a href="http://bl.ocks.org/ubergrafik/raw/18eaacfdb0206661fc90">Gravity and charge (based on the d3-cookbook example)</a><br>

#Examples
##From d3 cookbook by Nick Zhu
<ul>
    <li><a href="http://nickqizhu.github.io/d3-cookbook/src/chapter11/gravity-and-charge.html">Gravity and Charge</a></li>
    <li><a href="http://nickqizhu.github.io/d3-cookbook/src/chapter11/momentum-and-friction.html">Momentum and Friction</a></li>
    <li><a href="http://nickqizhu.github.io/d3-cookbook/src/chapter11/link-constraint.html">Link Constraint</a></li>
    <li><a href="http://nickqizhu.github.io/d3-cookbook/src/chapter11/arbitrary-visualization.html">Arbitrary Force Assisted Visualization</a></li>
    <li><a href="http://nickqizhu.github.io/d3-cookbook/src/chapter11/multi-foci.html">Custom Force Manipulation</a></li>
    <li><a href="http://nickqizhu.github.io/d3-cookbook/src/chapter11/force-directed-graph.html">Force Directed Graph</a></li>
</ul>