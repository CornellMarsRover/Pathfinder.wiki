Up to this point, you have learned the fundamentals of ROS development, as well 
as interacted with Python and C++ concepts and syntax. It's time to synthesize
what you've learned in this Capstone project. In this project, you will code up 
two nodes -- one in Python and one in C++ -- that, together, will read a list of
movement instructions and command the turtle to follow them. You will design the
format for specifying these instructions, write the parser node that converts 
them from text to some internal data structure you cook up, and finally, 
write the node that sends the parsed instructions to the turtle! But before we 
dive into the project, you need to learn a few new concepts.

# How do nodes talk to each other?

As we discussed before, our ROS-based system is comprised of dozens of independent 
programs called *nodes*. Since they're all running in their own processes, they 
all execute independently of one another. That is, one node can't affect the 
execution of instructions or state of another node by directly accessing and 
changing the variables inside of it. But obviously, the nodes have to work together 
or else there's no way the system would result in a coherent robot! 

It turns out that this problem is a really common one; in fact, you interact 
with it every day, using a little something called the Internet. We can observe 
that the structure of our node-based system is not too different from the 
structure of the Internet: a series of isolated programs communicating over a 
network. In the case of the Internet, those isolated programs are the web servers
that we fetch data from, and they, too, fetch data from each other. How does this 
flow of data between computers work? When you navigate to a website, you send a
*request* to that website's server asking for the contents of the page. In return,
the website sends you a *response* containing exactly what you asked for: text, 
stylesheets, scripts, images, etc. This is true for every interaction the Internet; 
when Google shows you the weather in its results page, it had to make a *request* 
to a weather website and got a *response* containing all that weather data. 

We actually solve the problem of inter-node communication in exactly the same 
way. There is an interface in ROS that accomplishes what I just described, called a
**service**. A service is basically two messages: a *request* and a *response*.
They are defined in a `.srv` file, which follows the same format as the `.msg` 
file that we saw earlier, except now it contains the format of two messages, 
both the request and the response. For example, you might have a service called
`GetBatteryPercentage.srv` that you can send a request to, and it responds with
the current battery level of the rover. You might have other services like 
`GetMotorVelocity.srv` (with a request parameter telling the service 
which motor you're asking about), `SetMotorVelocity.srv` (with yet another 
parameter telling the service what velocity to set the motor to), and more. 
In fact, the CMR codebase used to make extensive use of services to run the
entire rover.

Wait, *used to?!* Yes, used to. One of the big drawbacks of services is that 
they are very opaque; you can't get any feedback on the status of a service 
until after it has finished its execution and responded. There's also no way to
set a *timeout*, a time limit on its execution before giving up, on a request to 
a service. That means you could potentially wait forever for the result of sending 
a request to a service, and you wouldn't even know what's going on inside. Annoying.
Instead, we turn to a quite similar solution that solves these problems: **actions**.

# What are Actions?

> This section is mostly a summary of the official [actionlib](http://wiki.ros.org/actionlib) documentation.
> Check there if you're hungry for more information after reading this section.

Actions are *very* similar to services in that they work as follows: you send 
a request to a node, that node does some work, and then that node responds to you 
with the results. The person who sends the request is called the **client**. 
The person who receives the request, does the work, and sends the response is 
called the **server**. This is how they talk to each other:

![Client-Server Interaction Diagram](assets/capstone-client-server.png)

There may be an unfamiliar word in this diagram: **callbacks**. A callback is a 
function, passed as an *argument* to another function, that is called after some 
work is done. That may seem a little abstract, so here's a concrete example. When 
you send a request to an action server, you also send along a *callback* that 
takes in the response as an argument. When the action server responds, your 
callback function will be called which will have access to the response data. 
The reason it's called a callback function is because it doesn't execute right 
away; it's called back later.

Where services had two parts, the request and the response, the action server 
actually has *three* parts:
* **Goal**: a request. Clients send goals to servers, which tell the server 
to accomplish a certain task. Goals are messages that contain certain parameters
about the task. For example, to move the base of the rover, the goal would be a 
[Pose](https://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Pose.html) 
message with information about where the rover shold go.

* **Feedback**: for goals that take a long time, a server can periodically send 
incremental feedback to the client about the progress of the goal. For example, 
while the rover is moving to a point, it might tell the client where the rover 
is along its path. 

* **Result**: a response. Servers send results to clients exactly once, when the 
action is completed. For example, once the rover is done moving to the point, 
the result will tell the client that the move was completed successfully. 

Actions are specified using `.action` files. Here's an example action, called
`DoDishes.action`:

```
# Define the goal
uint32 dishwasher_id  # Specify which dishwasher we want to use
---
# Define the result
uint32 total_dishes_cleaned
---
# Define a feedback message
float32 percent_complete
```

Under the hood, the action library will generate six messages for your node:
* DoDishesAction.msg
* DoDishesActionGoal.msg
* DoDishesActionResult.msg
* DoDishesActionFeedback.msg
* DoDishesGoal.msg
* DoDishesResult.msg
* DoDishesFeedback.msg

You don't have to worry about what all these messages end up containing, but 
what you do need to notice is that you've seen messages before. *Surprise!* 
Actions are just an abstraction on top of the familiar topics and messages 
we saw before! It's just a lot easier to manage a single action instead of 
six individual messages, don't you think? 

This is all you need to know conceptually about actions to complete 
the capstone project. We'll walk through how to actually create actions 
once we get to that step in the project.

# The Capstone Project

> Make sure you're running VS Code inside the Pathfinder Vagrant box.

I've broken the project down into a bunch of steps, so that it's easier to
spread out the work. Please feel free to reach out to your buddy if you have 
any questions. This project is open ended, and you are encouraged to be creative 
with how you implement your turtle script parser and runner. 

The goal is to create a scripting language that lets you define shapes for the 
turtle to draw. 

## 0. Designing the turtle scripting format

We'll be using the ROS turtle simulator, the same simulator you used in previous
sections, for this project. The turtle itself takes in a [Twist](https://docs.ros.org/en/api/geometry_msgs/html/msg/Twist.html)
message, which includes both linear and angular velocity. That means the turtle 
can both move and rotate in the X and Y axes. However, it can get a bit cumbersome
to reason about the movement of the turtle solely in terms of velocity. 

Instead, we're going to specify a series of positions and orientations that the 
turtle must navigate to in a specified amount of time. Each of these declarations, 
of a final position, a final orientation, and a time period to move, is called 
an **instruction**. We can place a bunch of these instructions on their own lines 
to define multi-step paths for the turtle to take. 

You can design this scripting format, the format for specifying instructions, 
however you like. I've included a short example below so that you get the idea:

```
pos_x=3.0,pos_y=2.0;rot_x=0.5,rot_y=0.0;interval=3
pos_x=5.0,pos_y=2.0;rot_x=0.5,rot_y=0.0;interval=2
```

First, the turtle will go to position (3, 2) and arrive in the orientation 
(0.5, 0.0). It will take 3 seconds to get to its final position and orientation.
Once it arrives, it will then go to position (5, 2) and arrive in the orientation 
(0.5, 0.0). It will take 2 seconds to do that. 

Feel free to use this format for the scripting language, or come up with your own 
if you'd like. Then, proceed with the next step.

## 1. Setting up the package

In the [More ROS](More-ROS.md) section, we created a package called `my_first_package`
that we used to create the `turtle_mimic.launch` file. We could keep using this package 
to build our turtle scripting system, but we could also use some more practice 
creating packages. 

So, go ahead and create a new package called `turtle_scripting`: 

```
cd /Pathfinder/robot/src
catkin_create_pkg turtle_scripting actionlib message_generation roscpp rospy std_msgs actionlib_msgs
```

Eventually, 
this package will contain two nodes: the `turtle_script_parser` and the 
`turtle_script_runner`. We're going to create those in the following two steps.

Here's what the system will look like when we're done. Pay attention to how
data flows in between the different nodes:

![capstone diagram](assets/capstone-diagram.png)

Before we move on, open up the `package.xml` file and explore it a little. 
Fill it out with your own details. 

## 2. Creating the parser

As mentioned earlier, we're going to create a node called `turtle_script_parser`
which will read your turtle scripting files and store them in a data structure 
in memory. The node will then pass these instructions onto the `turtle_script_runner`,
which we'll make in the next step.

### Python Node Setup

In ROS, you can create nodes in either of two languages: Python and C++. The 
rover codebases uses a healthy mix of these two languages. We tend to use Python 
for nodes that do things like launch processes and other nodes, deal with files,
and so on, simply because it's easier to do those things in Python. We use C++ 
for nodes that are more computationally intensive, such as autonomous navigation 
and moving motors. One important thing to node is that our version of ROS, ROS
Melodic, only supports **Python 2.7**, so make sure you're using Python 2.7 syntax
and libraries.

Because it's easier to read and manipulate files in Python, we'll be using Python
for our parser node. Go ahead and create a folder called `scripts` inside the
`turtle_scripting` package. This is the conventional place to put Python nodes 
inside a ROS package - `src` is reserved for C++ nodes and libraries only. 

In that directory, create a file called `parser.py` and paste the following:

```python
#!/usr/bin/env python
import rospy 
import actionlib

def main():
    # Initialize this node with ROS.
    rospy.init_node('turtle_scripting')
    # TODO: Do stuff here
    pass

if __name__ == '__main__':
    try:
        main()
    except rospy.ROSInterruptException:
        # Thrown when the node is shut down.
        pass
```

The first line should go at the top of all Python ROS nodes. It tells ROS how 
to execute this file. Next,
we imported the `rospy` module, which you may recall is a build dependency that
we declared in our `package.xml`. It contains all the ROS libraries that we can
use to create nodes in Python. We also import `actionlib`, which will become 
important when (spoiler alert) we use actions a little later.
The rest of the code is standard Python boilerplate:
we declare a main function, which we're going to expand in a moment, and then we
call it if the script is being run at the top-level. The only other interesting 
thing here is catching the `ROSInterruptException`. ROS throws this exception
when the node is going to shut down, so that we can make sure we don't accidentally 
excecute any additional code afterwards.

Before we do anything else, we need to tell the compiler that this file exists. 
In order to do that, we have to open up our `turtle_scripting/CMakeLists.txt`
file. Look for a line starting with "catkin_install_python" (it should be near 
line 162) and uncomment the whole block. Change "scripts/my_python_script" to 
"scripts/parser.py" to match the name of your parser node's file. Every time you 
add a new file to the package, you'll probably need to update the `CMakeLists.txt`
file to let ROS know. 

### The Action Server

Now, it's time for the meat and potatoes of the parser node. Recall that nodes primarily 
operate by subscribing and publishing to topics, which carry data between them. 
Node structures are powerful because you can separate each step of the data 
pipeline into multiple nodes, and then carry the data between them in a simple
and visualizable matter (recall the RQT graph we saw in [More ROS](More ROS.md)). 
The rover software does this exact thing: to make the arm move via inverse kinematics,
the data travels from a user's input to an arm positioning node, to an inverse kinematics
interface node, to a subprocess node, back to the interface node, to a subsystem node,
to the hardware abstraction layer node, and finally onto ECE! 

We want this node to 1) read a file containing instructions, 2) parse them into
some programmatic representation, and 3) pass them onto the runner node. The user
has to provide the file, which they can do in one of two ways: they can publish
directly to a topic (which is what we did to make the turtle move in circles 
in [More ROS](More-ROS.md)), or they can send an action goal. Both would work fine,
but we'll elect to use an action here because it is the best abstraction for what
we're doing right now. **Use actions for more complex robot actions, like turning
on a light, moving to a certain place, etc. Use topics for everything else.**

So, we're going to make an **action server** using the Python actionlib package,
which will allow users to dispatch an action called `MoveTurtle.action`. The 
user will specify the location of the turtle scripting file when they send the
*MoveTurtleGoal* to the action server. Recall from earlier in this module that
**goals** are the "requests" that we send to an action server to dispatch an
action.

The first step is to go ahead and make our `MoveTurtle.action` file, so that 
ROS knows the actual contents that are expected for the *goal*, *result*, and 
*feedback* of this action. Create a directory called `action` next to your 
`scripts` folder (not inside of it, next to it). In there, create a file 
called `MoveTurtle.action` and type the following:

```
# goal
string script_path
---
# result
bool success
---
# feedback
int32 step
float32[] position
```

All done for that action file, right? If only it were so easy. You still need
to update `turtle_scripting/CMakeLists.txt` and add your brand new action file.
Open up `CMakeLists.txt` and uncomment the block that starts with `add_action_files`.
Delete the two example actions (`Action1.action` and `Action2.action`) and type 
`MoveTurtle.action` in their place. Also, uncomment the `generate_messages` 
block. It should look like this:

```CMakeLists
## Generate actions in the 'action' folder
add_action_files(
  FILES
  MoveTurtle.action
)

## Generate added messages and services with any dependencies listed here
generate_messages(
  DEPENDENCIES
  actionlib_msgs#   std_msgs
)
```

Now, we'll set up our action server inside the `main()` function of `parser.py`.
Add the following import to the top of the file:

```python
import turtle_scripting.msg
```

This lets us reference the action file within the Python code. It might say that
the import couldn't be resolved, but that's just a bug.

Now, let's go ahead and create our action server. In order to share some variables,
let's create a class that's responsible for holding this action server and its
associated functions:

```python
class MoveTurtleActionServer():


    def __init__(self):
        self.action_server = actionlib.SimpleActionServer(
            "move_turtle", 
            turtle_scripting.msg.MoveTurtleAction,
            execute_cb=self.callback,
            auto_start=False)
        self.action_server.start()
```

A few things to notice here. First, we named the action `move_turtle`, which is
something you can decide but that has to match when we send actions via the client. 
Next, we specify the action file that this action server will expect to receive. 
Actionlib will generate the `turtle_scripting.msg.MoveTurtleAction` Python object
for us, so notice this convention of appending "Action" to the end of the filename!
The last notable part is the `execute_cb=callback` part. This is the callback
function that will be called when this action server receives a goal. The rest
of it is standard boilerplate. 

Let's move on and create that callback function inside the `MoveTurtleActionServer`
class:

```python
def callback(self, goal):
    feedback = turtle_scripting.msg.MoveTurtleFeedback()
    result = turtle_scripting.msg.MoveTurtleResult()
    script_path = goal.script_path
    # TODO: ...
```

As you can see, we receive the `goal` object, which contains all the parameters 
specified inside the action file, so we go ahead and store the path to the 
turtle script in a local variable for convenience. We also construct the
Feedback and Result message objects so that we can use them later. 

Recall that feedback can be sent throughout the duration of the handling of the
action. Here's a short example of how we can publish feedback:

```python
feedback.step = 1
feedback.position = [0.5, 0.3]
self.action_server.publish_feedback(feedback)
```

We just set the variables (whose names and types are defined in the action file)
and then tell the action server to publish it to the client.

Recall that upon completion of the action, we give a response to the user called
the result. Here's how we send the result:

```python
result.success = True
self.action_server.set_succeeded(result)
```

We have our first action server built in Python! Within this `callback` function, 
go ahead and use your Python knowledge (and/or Google) to read the script file
line-by-line and parse out the information into their own variables.

In order to make sure we've done everything right, let's actually try to run
the parser node. Open up a terminal window and open up the Pathfinder Docker 
shell (`python3 scripts/pathfinder.py`). Then run `cd /Pathfinder` to go to
the root of the project folder. Run the following command:

```bash
bash build.sh
```

You can open up this script if you're curious about what it does. It's just a 
convenient script that runs a clean build of the ROS project. Once it's done,
youc can start the ROS master by running:

```bash
roscore
```

> If you're working on Avocado, then you might have an error saying that the 
> port is already in use. This is because ROS defaults to using port 11311, 
> which might be in use by someone else on the computer. To get around that,
> you need to change your port. Pick a different port (any number above 1024
> will suffice). To set it, first run `export ROS_MASTER_URI=http://localhost:[PORT]`
> and then run `roscore -p [PORT]` to tell ROS to use your chosen port.
> **You MUST run that `export` command in every terminal window if you change the port!

Now that the ROS master has started, open up another terminal, and run the
following series of commands:

```bash
cd /Pathfinder/robot
source devel/setup.bash
rosrun turtle_scripting parser.py
```

The `source...` line tells ROS where to look for your node files, and the
`rosrun...` command starts up the parser node. If all is well, nothing should
happen. That's because we haven't sent any goals yet.

Once you've done that, you can see that we have reached a roadblock: how do we
actually *use* this data? Recall from the diagram above that the parser needs
to talk to the runner after reading each line to tell the turtle where to go
next. Since the runner doesn't have any subscribed topics yet, we don't actually
have a way to talk to the runner! In fact, we haven't even created it yet, which
is what we need to do next. So, for now, leave a little TODO comment and we'll
finish the parser once we finish the runner.

## 3. Creating the runner

> **Fun fact:** Despite the name of this node, turtles cannot run. They're actually
> well-known for being really slow.

TODO: Finish

## 4. Tying it all together

TODO: Finish
