The rover's controls software is built on top of the Robot Operating System (ROS). 
ROS is a popular flexible framework for writing robot software. Despite the name,
it's actually not an operating system; rather, it's a collection of tools and 
frameworks that help us create modular robotic software. ROS is used in some 
parts of industry, like some self driving companies (ex. Cruise Automation) and 
research groups. Even in places where ROS itself is not used, the concepts 
are widely used throughout the field of industrial robotics. 

In this module, we're going to look through some of the fundamentals of ROS.
Much of the contents of this module are based on the [official tutorials](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes).

# Nodes

**Nodes**, known in non-ROS contexts as "modules" or "components," are packages 
that provide some of the functionality of the overall rover. For example, we have 
a node that fetches data from the GPS, a node that listens to input from the 
joystick, and a node that launches other nodes. Although individual nodes generally 
only focus on one task, all the nodes work together to provide the full rover 
functionality.

Nodes can communicate each other by publishing to, and subscribing from, **Topics**.
You can think of topics like messenger channels, where different nodes can send 
and receive messages that are then read by other nodes. It's like a big node 
group chat. 

In a literal sense, a node is nothing more than an executable C++ file with a 
main function, that exists within a **ROS Package**. A package is just a folder 
that contains related code (like a package in Java and Python) that gets compiled 
together.

## Roscore

`roscore` is the first thing you should run when using ROS. This will start a 
bunch of core ROS functionality, including the ROS Master, which keeps track of 
all the nodes in your project and makes sure they can talk to each other.

To run this command, we will need to enter the shell of your Docker container. 
So, open up a new Terminal window and type the following two commands:

```sh
python3 path/to/pathfinder.py
roscore
```

The output will look something like this:

![Running roscore](assets/ros-roscore.png)

If it does, that's great! If not, reach out to someone on Slack for assistance.

## Rosnode

Now, we have a `roscore` running, which is managing all our nodes. But... how do
we actually see the nodes? Enter `rosnode`. It's a useful command that shows some
info about currently running ROS nodes.

Open up a **new terminal window** (do not close the one you ran `roscore` in), 
enter the Pathfinder shell (by running that `pathfinder.py` script), and run:

```sh
rosnode list
```

You'll see a single node in the output: "/rosout". That's the default node that 
runs with every ROS instance; it collects and logs the debug output of each 
node. Now, run the following:

```sh
rosnode info /rosout
```

This will print some useful information about this node. For example, we can 
see that it publishes to the topic "/rosout_agg" and subscribes to the topic 
"/rosout". It's often useful to see what data each node takes as input, and 
gives as output. We're going to talk more about topics in a later section.

## Rosrun

So, now we know how to inspect nodes, but how do we run them? With `rosrun`!

Run the following command in your terminal:

```sh
rosrun turtlesim turtlesim_node
```

You'll be greeted with the following window:

![Turtlesim](assets/ros-turtlesim.png)

> It's likely that you'll get the error: "Could not connect to any X display."
> This could be because you have not started the X Server on your computer. 
> If you're on macOS, open XQuartz and type `xhost + 127.0.0.1` in the xterm.
> If you're on Linux, open a new terminal window and type `xhost + 127.0.0.1`.
> If you're on Windows, TODO: finish the Windows instructions.
> After that, try the previous command again.

It's a turtle! How adorable. This is a simple simulator that ROS has provided 
to us, as a toy example to demonstrate nodes. Fun fact: the turtle changes each 
time you open the simulator.

Let's see how that affected our node list. Open up a **new terminal**, run the
`pathfinder.py` script as we did before, and then run the following:

```sh
rosnode list
```

You should now see a new node showing up, "/turtlesim". That's the turtle 
simulator!

So that's great and all, but how do we actually get the turtle to do something?
Well, that is the perfect segue to...

# Topics

Topics are how nodes communciate with each other. The best way to introduce 
the... *topic* (pun intended) is through an example. First off, open the 
turtle simulator from the previous section if you haven't already.

Now, in a **new terminal**, run the `pathfinder.py` script as we did before, 
and then run the following:

```sh
rosrun turtlesim turtle_teleop_key
```

Now, keeping your terminal as the active window, you can use the arrow keys on 
your keyboard to move the the turtle around! 

Once you're done admiring this testudinal terror, we can move on to looking at 
how these two separate nodes &mdash; the turtlesim and the teleop_turtle &mdash;
are communicating. 

> If you're curious, teleop is short for teleoperation. That is, remote operation.

## The RQT graph

`rqt_graph` is a visualization tool that shows us what's going on in the system. 

In a **new terminal**, run the `pathfinder.py` script as we did before, 
and then run the following:

```sh
rosrun rqt_graph rqt_graph
```

This will open up the graph:

![RQT graph](assets/ros-rqt-graph.png)

You can clearly see that the teleop_turtle node is communicating with the turtlesim
node via the "/turtle1/cmd_vel" topic. You can infer from the title that
this topic sends velocities to the turtle, which then moves at the desired speed.

## Rostopic

The `rostopic` tool is similar to the `rosnode` tool, as it allos you to get info
about topics.

A very useful command that you'll find yourself using time and time again on Rover
is `rostopic echo [topic]`. Let's see it in action.

In a **new terminal** (yeah, I know, lots of terminals), run the `pathfinder.py` 
script as we did before, and then run the following:

```sh
rostopic echo /turtle1/cmd_vel
```

At first, you won't see anything. This command actually gives you a **live feed**
of all the data being published to that topic. If you go back to your teleop 
terminal window and press some arrow keys, and then come back to the rostopic
echo screen, you'll see some output:

![rostopic echo](assets/ros-rostopic-echo.png)

Cool, right? You can exit the echo screen using `Ctrl`+`C`.

> What if I told you that `rostopic echo` was a node? No, really, it's true.
> Go back to the RQT Graph window and press the refresh button in the top
> left. You'll see that a "rostopic_..." node is now also *subscribed* to 
> the cmd_vel topic. 

We can also list out all of the currently active (i.e. subscribed or published to) 
topics using the `rostopic list` command. 

# Messages

Topics are neat and all, but how is this data actually getting sent? The data 
that flows over a topic is called a **message**. Messages help ensure that 
the receiving node can understand what's being sent to them over the topic by 
enforcing the structure and types of data values in the message. Recall how 
the output to `rostopic echo` included some stuff about "linear" and "angular" 
x, y, and z values. That stuff is defined in a message!

Using the same terminal you were using to run the `rostopic` commands from 
the previous section (or, if you don't have a terminal open, you know the 
drill by now), run the following command:

```sh
rostopic type /turtle1/cmd_vel
```

The output should be `geometry_msgs/Twist`. This is a built-in message type that 
describes a linear and an angular velocity (a "twist"). We can get more info 
about this message, such as the types of each variable within, by using the 
following command:

```sh
rosmsg show geometry_msgs/Twist
```

You'll see the following output:

![Twist](assets/ros-twist.png)

Let's use this information to publish to the topic!

## Publishing to a topic

As you may have guessed, the teleop node was actually taking your key presses 
and using them to publish a `geometry_msgs/Twist` message to the `cmd_vel` topic. 
We can actually do this ourselves; in fact, we make extensive use of topic 
publishing in the CMR code base (as do all ROS codebases). We don't have 
any code (yet), so let's use the handy `rostopic pub` command to publish something.

Using the same terminal as you did to run `rosmsg show` previously, run the
following (feel free to copy-paste; we'll break it down in a second):

```sh
rostopic pub -1 /turtle1/cmd_vel geometry_msgs/Twist -- '[2.0, 0.0, 0.0]' '[0.0, 0.0, 1.8]'
```

Check your turtle! It moved a quarter circle.

![Quarter circle](assets/ros-turtle-pub.png)

What did all those arguments mean? Let's break it down.

* `-1` makes rostopic only publish one message and then exit.
* `/turtle1/cmd_vel` is the *topic* we want to publish to.
* `geometry_msgs/Twist` is the *type* of message we want to send.
* `--` tells the command parser that anything that comes after should *not* be 
parsed as a command. This is important because the remainder of the command is 
our message.
* `'[2.0, 0.0, 0.0]' '[0.0, 0.0, 1.8]'` are the linear and angular vectors.
