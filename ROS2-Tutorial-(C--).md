Note: the link to the official tutorial is here: docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html.](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html) The version that I wrote below is essentially identical, but provides WAY more surrounding context and explains ROS concepts in a much more digestible way, especially for first timers. The **full code solutions/implementations** can also be found here.

This page is designed to teach you the minimum you need to know to write and use code in ROS2. You will also gain an understanding of basic linux commands. By the end, you will have learned all of the basics, including how to create a workspace, package, and nodes, with the end result being a working publisher and a working subscriber node. You will also learn the commands to run the nodes and the minimum boilerplate needed to configure your package.

Before starting this tutorial, see [ROS2 Basics](ROS2-Basics) to gain a conceptual understanding of ROS2. This tutorial will assume you have that knowledge. This tutorial is written in **C++**. See [ROS2 Tutorial (Python)](ROS2-Tutorial-(Python)) the **Python** version here.

**Let's Get Started!**

# Creating a Workspace
In ros2, you can actually name your workspace anything. When you clone the *qkrt-nav* repo, you can technically change it's name. For example, on my computer, I have it as `an_ws` (autonav workspace), but changing it requires you to remove the `build`, `install` and `log` folders, re-run `colcon build`, and edit your `.bashrc` file such that the command that sources your ROS2 underlay has the updated workspace name. Basically, try to not change it once it's made.

For this tutorial, we will be using some temporary names. Feel free to remove all of these files upon completion, or you can reference them in the future if you decide to keep them.

To get started, open a new terminal. Navigate to your home directory with
```cd ~/```
> cd is a standard linux command which stands for **change directory**

To make a workspace, run the command
```mkdir -p my_ws/src```
>- *mkdir* is a standard linux command which stands for **make directory**
>- The -p stands for *parent*, allowing you to make both `my_ws` and `src` inside of it

The file named `src` stands for **source**. It is where all of the ROS2 packages live. The code is contained inside of those pacakages.

# Validating Workspace and Compiling Packages
Right now, there are zero packages inside of `src`. Let's navigate back to the workpace (also called **root directory**) to ensure the workspace is set up properly, and then run the following command:
```bash
cd ~/my_ws
colcon build
```
Colcon is the ROS2 compiler. Everytime you change the contents of packages, you must navigate to the root directory and run this command to recompile your packages. These are what colcon build creates in your workspace:

- build/ is the quote unquote 'scratch space', including compiled object files and other intermediate junk. It allows future `colcon build` commands to rebuild only what changed from previous builds.
- install/ holds the finished product: executables, libraries, launch files, configs and setup.bash. It's the only folder ROS actually uses at runtime.
- log/ has logs from each build. It's basically more detailed logs than what is outputted in the terminal by ROS. Look here when a build fails and the terminal output wasn't enough.

These files are more useful for ROS than for us. **We can therefore pretty much ignore them**, but now you know what they are. To view these files, you can open up your file explorers and navigate to your workspace to see them visually, or you can run the following command from your root directory:
```ls```
> **ls** stands for **list**, allowing you to get a list of all files and directories in your current directory that you navigated to in terminal.

# Creating a Package
To make a package, you can navigate back to `src`, and then run the subsequent command: 
```bash
cd src 
ros2 pkg create my_pkg --build-type ament_cmake --license Apache-2.0
```
> This command creates a package with a **cmake** (C++) build type. 

Python packages can support and build only python nodes. The tradeoff is that the setup is much simpler. On the other hand, C++ Packages can run both C++ and Python nodes, however you must learn the basics of the **CMake**. Cmake is a build system generator which is used to essentially tell the C++ compiler what it needs to compile, and how to compile it. The basics of it are explained in [ROS2 Basics](ROS2-Basics), which will also be copied here to complete the tutorial.

Navigate to your package with
```bash
cd my_pkg
```

and run
```bash
ls
```

The correct output should be: `CMakeLists.txt  include  LICENSE  package.xml  src`. These are all of the new folders that were generated in the package. Lets look at each one:

- LICENSE: the Apache 2.0 license text, which says how others may use your code.
- CMakeLists.txt: the build instructions: which .cpp files to compile into nodes, what libraries they need, and which extra files (launch, config) to install.
- package.xml: the package's ID card, with its name, version, maintainer, license and dependencies.
- include/my_pkg/: where your header files (.hpp) go. Empty to start.
- src/: where your C++ source files (.cpp) go. Empty to start.

# Writing a Publisher from Scratch
Finally, let's get to code generation. Navigate to my_pkg/src/my_pkg/ and create a Python script. This will become a node.
```bash
cd my_pkg #Assuming you're already in my_ws/src/my_pkg. You should now be in my_ws/src/my_pkg/src
nano my_publisher.cpp
```
> **nano** creates the file if not already present, and opens the terminal code editor called Nano. 
> To save/exit, hit **Ctrl+O** to save the empty contents, hit **Enter** to confirm, and then hit **Ctrl+X**

If you have VSCode installed and prefer using that, you may navigate back to your root directory with `cd ~/my_ws` and running
```code .```
>The dot (.) stands for all files within the directory

Let's start writing some code! You're going to write two nodes where one publishes a message and the other subscribes to it and prints it out. Note, I will try to explain this as easy as possible since it's not super clear by reading documentation alone.

The most basic barebones node has the following three items: 
- The import section, where you import your libraries and dependencies, such as tools from other packages, or the message type that you want to publish
- The code section
- The main function with startup/shutdown code

Let's start writing! The first and most important line is importing the ROS client library so you can use and extend everything that ROS provides. For this specific tutorial, we want the Node library, and we want to publish a custom message (a **String** type). Lets add that all in:

```cpp
#include <chrono>
#include <functional>
#include <memory>
#include <string>
//----------------
#include "rclcpp/rclcpp.hpp"    //Import ROS C++ client Library
#include "std_msgs/msg/string.hpp"
using namespace std::chrono_literals;
```
>ROS2 comes pre-installed with standard packages, such as **std_msgs** (standard messages). They have already defined a String type message for us, so we are importing it. Of course, you can create your own, but not in this tutorial. We also explicitly import the libraries that will be used in the code such as chrono, functional, memory, and string. 
>
>NOTE: rclcpp/rclcpp.hpp is a convenience header. It pulls in the whole rclcpp API at once — nodes, publishers, subscriptions, services, timers, parameters, executors, rates, wait sets, and more — so every translation unit that includes it is compiled against features it never uses. Outside of the tutorials, prefer including only the headers for the specific API calls you actually use. For example, rclcpp::Node is declared in rclcpp/node.hpp, rclcpp::spin in rclcpp/executors.hpp, and rclcpp::init and rclcpp::shutdown in rclcpp/utilities.hpp. The saving is largest in translation units that never create or spin a node — headers, plugins, and helper libraries that only need something small like rclcpp/qos.hpp or rclcpp/time.hpp — because rclcpp/node.hpp and rclcpp/executors.hpp are large in their own right. rclcpp/rclcpp.hpp is little more than a list of these headers, so it is a good place to start when working out which ones you need (paragraph was copied from the official ROS2 tutorial, not from chatgpt). You can save build time like this.

Let's make the node now:
```cpp
class MyPublisher : public rclcpp::Node  //Inherit all Node functionalities
{
    public:
        MyPublisher() : Node("my_publisher")  //Class constructor + initialize the base class
        {
        }
    private:
    
}
```
> This reads as "Make a class, call it minimal publisher, and have it **extend the pre-made ROS2 node class**". The name of the node, i.e. "my_publisher" is a required argument when calling the base class.
> The name 'minimal publisher' can be changed to whatever you like, such as `'[insert name] node'`

Let's create the variables and attributes we need. We will need an object to publish our message, a timer to call a function that publishes our message, and a variable to count how many messages we've published. Let's add that into our class:

```cpp
    private:
        rclcpp::Publisher<std_msgs::msg::String>::SharedPtr publisher_;  //ROS2's publisher class
        rclcpp::TimerBase::SharedPtr timer_;  //ROS2's own timer class
        size_t count_ = 0;
```
>rclcpp uses **shared_ptr everywhere** because your node's parts are genuinely shared. Your publisher is held by your code and by ROS's internals, and your node is held by main and by the executor that runs its callbacks. So ROS hands out SharedPtrs, and you use them by default.
>
>*size_t* is an unsigned whole number (never negative) that's big enough to hold the size of anything in memory. On a normal 64-bit computer, it's a 64-bit unsigned integer.

A std::shared_ptr is a C++ smart pointer that shares ownership of an object on the heap. It keeps count of how many shared_ptrs point at the object, and deletes the object automatically when the last one goes away. You never call delete yourself. If you've never heard of a pointer or smart pointer, it is imperative that you learn it on your own time so that the rest of ROS2 makes sense.

Let's now register the publisher and timer with ROS and enable their functionalities. We can do this by adding the following :
```cpp
    public:
            MyPublisher() : Node("my_publisher")
            {
                this->publisher_ = this->create_publisher<std_msgs::msg::String>("my_topic", 10);
                this->timer_ = this->create_wall_timer(500ms, std::bind(&MyPublisher::timer_callback, this));
            }
```
> create_publisher take arguments in the format <type>("topic_name", msg_queue_size)
>
> create_tall_timer takes arguments in the format (time, callback_function) with std::bind. There is a more modern version, see below.
>
>std::bind: C++ builds an in-between function for you that calls timer_callback() on this node, and the timer calls that every 500ms. You can also use a lambda function: you write that in-between function yourself, `[this]() { timer_callback(); }`, and the timer calls it every 500ms, which in turn calls timer_callback().

What we've done here is we've created a timer object, and defined a timer period, meaning it will activate every 0.5 seconds. When the timer activates, it calls a function called timer_callback. A callback is a function you hand to something else to call for you when an event happens, such as a timer ticking or a message arriving, instead of calling it yourself (ROS handles the timer ticking event). We haven't defined the callback yet, so let's define it.

```cpp
    private:
        void timer_callback()
        {
          auto message = std_msgs::msg::String(); //Create new string message
          message.data = "Hello, world! " + std::to_string(count_++); // "Hello, world! [count]"
          RCLCPP_INFO(this->get_logger(), "Publishing: '%s'", message.data.c_str()); //Log the message to terminal
          this->publisher_->publish(message); //publish the message
        }
        // Fields and attributed go underneath - standard ROS2 convention
```
>Note: C++ logs with macros that take this->get_logger() as their first argument: RCLCPP_INFO(this->get_logger(), ...), RCLCPP_WARN(this->get_logger(), ...), RCLCPP_ERROR(this->get_logger(), ...), and RCLCPP_FATAL(this->get_logger(), ...), depending on what type of message you want to log. They use printf-style formatting, e.g. RCLCPP_INFO(this->get_logger(), "Count: %zu", count_);.

Notice how here, we referenced the publisher object we created earlier and we're now blasting the message out across my_topic, which we defined earlier. We also called ROS2's logger with `RCLCPP_INFO(this->get_logger(), ...)`, so it will ouput that message to the terminal.

Lastly, let's define the main function:

```cpp
int main(int argc, char * argv[])
{
  rclcpp::init(argc, argv); //Initialize ros cpp client library
  rclcpp::spin(std::make_shared<MyPublisher>()); //make a shared pointer to our publisher, and "spin the node"
  rclcpp::shutdown(); //shutdown everything when the user hits ctrl+C to kill all processes
  return 0;
}
```
>rclpy.spin(node) keeps the node running and waiting, calling its callbacks whenever timers fire or messages arrive, until you stop it with Ctrl+C. It doesn't literally spin the node.

You can copy paste this since this is mostly standard, but you can modify main as you see fit if you want to add extra logic.

**Congratulations!** You've just built your first node. Let's set it up and run it.

## Add dependencies

Navigate one level back to the my_ws/src/my_pkg directory, where some setup files have been created for you.

Open package.xml with your text editor. Make sure to fill in the <description>, <maintainer> and <license> tags:

```bash
<description>Examples of minimal publisher/subscriber using rclpy</description>
<maintainer email="you@email.com">Your Name</maintainer>
<license>Apache License 2.0</license>
```

After the lines above, add the following dependencies **corresponding to your node’s import statements**:
```xml
<exec_depend>rclcpp</exec_depend>
<exec_depend>std_msgs</exec_depend>
```
This declares the package needs rclppp and std_msgs when its code is executed.

Make sure to save the file.

## 2.3 CMakeLists.txt

Given that you have have a C++ package, you will have a CMakeLists.txt file. Think of this file as an instruction sheet that tells the compiler how to translate your C++ script into executable files. You must do the following steps to tell the compiler how to build your packages. Open `CMakeLists.txt`. Below the existing `find_package(ament_cmake REQUIRED)`, add the dependencies:

```cmake
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)
```

Next, add the executable and name it `my_publisher` so you can run the node with `ros2 run`:

```cmake
add_executable(my_publisher src/my_publisher.cpp)
ament_target_dependencies(my_publisher rclcpp std_msgs)
```
>Adds executable called my_publisher at src/my_publisher.cpp, starting from **inside your package**. Resolves the depencies between your publisher, and rclcpp and std_msgs.

Finally, add the `install(TARGETS ...)` section so `ros2 run` can find the executable:

```cmake
install(TARGETS
  my_publisher
  DESTINATION lib/${PROJECT_NAME})
```

# Writing the Subscriber Node
At this point, a good exercise would be to and create the same skeleton, **without copying and pasting your publisher**.

## What's Different?
1. When you write the constructor `MyPublisher() : Node("my_publisher")`, change all the names to `'my_subscriber'`.
2. Instead of creating a publisher, create a subscriber with
```cpp
    rclcpp::Subscription<std_msgs::msg::String>::SharedPtr subscription_;
    subscription_ = this->create_subscription<std_msgs::msg::String>("my_topic", 10, std::bind(&MySubscriber::topic_callback, this, std::placeholders::_1));
```
3. When you define your new private callback function `void topic_callback(const std_msgs::msg::String & msg) const {}`, **Call ROS2's logger and output the message** 
```cpp
    RCLCPP_INFO(this->get_logger(), "I heard: '%s'", msg->data.c_str());
```
**Make sure to follow the same steps to add my_subscriber.cpp to the cMakeLists file.**

For the full subscriber code, it is written in the official ROS2 tutorials page at: https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html

# Build and Run

You likely already have the rclpy and std_msgs packages installed as part of your ROS 2 system. It’s good practice to run rosdep (more info and full tutorial at https://docs.ros.org/en/humble/Tutorials/Intermediate/Rosdep.html) in the root of your workspace (my_ws) to check for missing dependencies before building:
```rosdep install -i --from-path src --rosdistro humble -y```

In the root of your workspace, compile the packages with colcon:
```colcon build```

You can also run:
```colcon build --symlink-install```
>--symlink-install makes install/ link back to your source files instead of copying them, so edits to Python files, launch files and configs take effect without rebuilding. 

Open two terminals. Remember to always source your overlay in terminal with 
```source install/setup.bash```

In the first terminal run:
```ros2 run my_pkg my_publisher```

In the second terminal run:
```ros2 run my_pkg my_subscriber```

You should now see that one node publishes your message and the other subscribes and outputs it. Hit `ctrl+c` to exit from the terminals.

## Debugging and Helpful Tips

| Command | What it does |
|---|---|
| `ros2 topic list` | shows all active ROS2 topics |
| `ros2 node list` | shows all active ROS2 nodes |
| `ros2 topic echo /topic_name` | outputs the data published to that topic. Add `--once` to get only the most recent message instead of a continuous stream. Add `--field` to return only the requested field (such as `--field angular_velocity.z`) |
| `ros2 topic info /topic_name` | shows the number of publishers and subscribers currently active. Add `--verbose` to see QoS policies (see [Nav2 Architecture § QoS](Nav2-Architecture#quality-of-service-qos-policies)) |
| `ros2 topic hz /topic_name` | shows the publishing frequency of a topic, in Hz |
| `ros2 interface show interface_name` | shows the structure of data within a message. `interface_name` follows a structure of `collection/type/name`, for example the standard String message is `std_msgs/msg/String` |
| `ros2 topic pub /topic_name interface_name "data"` | manually publishes data via terminal, where data matches the message type. Good for testing |
| `ros2 service call …` | same as the above but with a service |

Use **ctrl+C** to cancel all active processes in your terminal.

# Congratulations!
You've built ROS2 nodes from scratch.
