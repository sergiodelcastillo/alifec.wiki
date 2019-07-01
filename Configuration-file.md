## Configuration file
The configuration file allows to modify default values. The available options are:

**pause.between.battles**

Time to wait between battles during simulation of multiple battles.

**contest.name**

The name of the current contest. The software can only load one specific contest.

**contest.mode**

There are two options: 
* 0 (programmer): designed to be used by the competitor when it is developing the strategy. The framework does perform specific checks and do not store any simulation information. 
* 1 (competition): designed to run the competitions. The framework will save every battle result in order to have an history during the competition.

**nutrients**

List of nutrients to be used in the competition separated by comma. 
* 1: Inclined Plane
* 2: Vertical Bar
* 3: Rings
* 4: Lattice
* 5: Two Gaussiangs
* 7: Balls
* 100: Famine distribution

**countdown.display**

If this property is true then an initial countdown will be displayed before starting the simulation.

**countdown.max**

if countdown.display is true, then this property will set the value to start the countdown.

### Configuration sample

`pause.between.battles=200`

`contest.name=Contest-01`

`contest.mode=0`

`nutrients=1,2,3,4,5,100,`

`countdown.display=true`

`countdown.max=3`

