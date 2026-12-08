rqt_action
==========

``rqt_action`` shows the definition of the ROS 2 action types: the fields of their goal, result and feedback.
It is an `rqt <https://docs.ros.org/en/rolling/p/rqt/>`_ plugin: it runs in its own window, or inside ``rqt`` next to other plugins.

It only reads the action types that are installed: it doesn't need any running node, and it doesn't send goals.
To send a goal, use ``ros2 action send_goal``.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-action
   $ ros2 run rqt_action rqt_action

Choose a package and an action type, and press ``+``:

.. image:: images/rotate_absolute.png
   :alt: rqt_action showing the goal, result and feedback of turtlesim_msgs/RotateAbsolute
   :width: 600

Follow :doc:`tutorials` to find the goal of the turtlesim action, and send it.

.. toctree::
   :maxdepth: 2

   self
   tutorials
   Package information </standards>

1. Running it
-------------

* ``ros2 run rqt_action rqt_action`` opens ``rqt_action`` in its own window.
* ``rqt -s rqt_action`` does the same, from ``rqt``.
* ``rqt`` opens ``rqt``: add ``rqt_action`` from ``Plugins > Actions > Action Type Browser``.

2. Browsing an action type
--------------------------

* The first list has the packages that define actions, in alphabetical order.
* The second list has the actions of the chosen package.
* ``+`` adds the chosen action at the bottom of the tree, as three rows: ``Action Goal``, ``Action Result`` and ``Action Feedback``.
  Several actions can be added.

Each row has three columns:

* ``Tree``: the name of the field. Click the arrow to see the fields inside it.
* ``Type``: its type. ``float32`` is shown as ``float``, and ``float64`` as ``double``; the other basic types are as in the ``.action`` file, like ``int32``.
  Arrays are ``sequence<...>``, like ``sequence<int32>``. Nested messages are ``package/Type``, like ``builtin_interfaces/Duration``.
* ``Path``: the path of the field from the action, like ``turtlesim_msgs/RotateAbsolute/Goal/theta``.

Nested messages can be opened, but arrays of messages (``sequence<...>``) can't: they are empty.

Right click a selected row for more actions:

* ``View Text`` opens a window with the definition as text:

  * on ``Action Goal``, ``Action Result`` or ``Action Feedback``: the whole action, with ``---`` between the goal, the result and the feedback;
  * on a nested message, like ``trajectory_msgs/JointTrajectory``: that message;
  * on a field with a basic type, like ``float``: only the type.

* ``Remove message`` removes the row, with its fields. Only top level rows can be removed: see :ref:`Known issues`.

Select the row first, with a left click: the right click doesn't change the selection, and without a selection it shows no menu.

The added actions are not saved: ``rqt_action`` starts empty.

.. _Known issues:

3. Known issues
---------------

* ``Remove message`` on a field removes the top level row with the same position instead:
  on the field ``delta`` of ``Action Result``, the first one inside it, it removes ``Action Goal``, the first top level row.
* ``View Text`` on an array of messages, like ``sequence<control_msgs/JointTolerance>``, does nothing,
  and prints ``ModuleNotFoundError: No module named 'sequence<control_msgs'`` in the terminal.
* The text of ``View Text``, like the ``Type`` column, shows ``float32`` as ``float`` and ``float64`` as ``double``:
  ``float theta`` instead of ``float32 theta``.
  ``ros2 interface show turtlesim_msgs/action/RotateAbsolute`` shows the original definition.
* The actions of a package are not sorted, and their order changes from one run to the other.
* The first list is labeled ``Message:``, not ``Action:``.
* ``rqt_action`` needs ``get_message_constants_from_class()`` of ``rqt_py_common``, added by
  `rqt#371 <https://github.com/ros-visualization/rqt/pull/371>`_ after the release 2.0.5 of ``rqt``.
  With an older ``rqt_py_common``, the plugin doesn't load: ``ImportError: cannot import name 'get_message_constants_from_class'``.
