Tutorial
========

`turtlesim <https://docs.ros.org/en/rolling/p/turtlesim/>`_ has an action to turn the turtle to an angle.
This tutorial uses ``rqt_action`` to find what its goal, its result and its feedback contain, then sends a goal with ``ros2 action``.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-action ros-rolling-turtlesim

Open a new terminal for each command that keeps running, and source ROS 2 in each one.

1. Find the action
------------------

Start turtlesim:

.. code-block:: console

   $ ros2 run turtlesim turtlesim_node

List its actions, with their types:

.. code-block:: console

   $ ros2 action list -t
   /turtle1/rotate_absolute [turtlesim_msgs/action/RotateAbsolute]

The action ``/turtle1/rotate_absolute`` has the type ``turtlesim_msgs/action/RotateAbsolute``.

2. Look at the action type
--------------------------

.. code-block:: console

   $ ros2 run rqt_action rqt_action

* In the first list, choose ``turtlesim_msgs``. Type the first letters of a name to jump to it.
* In the second list, choose ``RotateAbsolute``.
* Press ``+``.

Three rows appear. Click the arrow of each one to see its fields:

.. image:: images/rotate_absolute.png
   :alt: rqt_action showing the goal, result and feedback of turtlesim_msgs/RotateAbsolute
   :width: 600

* The goal has ``theta``: the angle to turn to, in radians.
* The result has ``delta``: how much the turtle turned.
* The feedback has ``remaining``: how much it still has to turn.

Their type is ``float``: ``float32`` in the ``.action`` file.

Click ``Action Goal``, then right click it, and choose ``View Text``:

.. image:: images/view_text.png
   :alt: The definition of RotateAbsolute as text
   :width: 500

The text has the goal, the result and the feedback, separated by ``---``. Close it with ``Close``.

3. Send a goal
--------------

The goal only needs ``theta``. Turn the turtle to 1.57 radians, 90 degrees, and print the feedback:

.. code-block:: console

   $ ros2 action send_goal --feedback /turtle1/rotate_absolute turtlesim_msgs/action/RotateAbsolute "{theta: 1.57}"
   Waiting for an action server to become available...
   Sending goal:
        theta: 1.57

   Goal accepted with ID: 5726c095cec2444a98846198c6368338

   Feedback:
       remaining: 1.5700000524520874

   Feedback:
       remaining: 1.5540000200271606
   ...

   Result:
       delta: -1.5520000457763672

   Goal finished with status: SUCCEEDED

The turtle turns to face up. The feedback ``remaining`` goes down to 0 while it turns, and the result ``delta`` is the angle it turned.

4. Look at a bigger action
--------------------------

Goals can contain other messages. In ``rqt_action``, choose ``control_msgs`` and ``FollowJointTrajectory``,
the action that robot arm controllers use, and press ``+``. Open its ``Action Goal``:

.. image:: images/follow_joint_trajectory.png
   :alt: The goal of control_msgs/FollowJointTrajectory, with nested messages
   :width: 600

``trajectory`` is a ``trajectory_msgs/JointTrajectory``: click its arrow to see its fields,
or select it and choose ``View Text`` in the right click menu to see its definition.
``path_tolerance`` is an array of messages, ``sequence<control_msgs/JointTolerance>``: it can't be opened,
but ``View Text`` on it shows the fields of ``control_msgs/JointTolerance``.

If ``control_msgs`` is not in the list, install it with ``sudo apt install ros-rolling-control-msgs``, and restart ``rqt_action``.

To remove an action from the tree, select any of its rows, and choose ``Remove message`` in the right click menu:
its ``Action Goal``, ``Action Result`` and ``Action Feedback`` are removed.
