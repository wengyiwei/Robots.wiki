<html><body>
<!--StartFragment--><div align="center">
<p><img src="https://github.com/visose/Robots/raw/master/docs/Images/iconRobot.svg" alt="Robots"></p>
</div>
<p>Robots is a Grasshopper plugin for programming and simulating ABB, 
KUKA, UR and Staubli robots. Special care is taken to have feature 
parity between all manufacturers and have them behave as similar as 
possible. The plugin can also be used as a <code>.NET</code> library to create robot programs through scripting inside Rhino (using <code>Python</code>, <code>C#</code> or <code>VB.NET</code>). Advanced functionality is only exposed through scripting.</p>
<h2><a id="user-content-prerequisites" class="anchor" aria-hidden="true" href="https://github.com/visose/Robots/wiki#prerequisites"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Prerequisites</h2>
<ul>
<li>Rhinoceros 3D version 7 (Win or Mac)</li>
<li>.NET Framework 4.8 in Windows</li>
</ul>
<h2><a id="user-content-upgrading-from-an-older-version" class="anchor" aria-hidden="true" href="https://github.com/visose/Robots/wiki#upgrading-from-an-older-version"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Upgrading from an older version</h2>
<ol>
<li>Delete <code>Robots.gha</code> and <code>Robots.dll</code> from the <code>Grasshopper Components</code> folder.
<blockquote>
<p>Applies when upgrading from versions older than 1.0.0</p>
</blockquote>
</li>
<li>The existing libraries in your documents folder will take preference over installed libraries. Check the <a href="https://github.com/visose/Robots/wiki/Robot-libraries">robot libraries</a> section.
<blockquote>
<p>Applies when upgrading from versions older than 1.1.0</p>
</blockquote>
</li>
</ol>
<h2><a id="user-content-installation" class="anchor" aria-hidden="true" href="https://github.com/visose/Robots/wiki#installation"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Installation</h2>
<ol>
<li>Install in <strong>Rhino 7</strong> using the <code>_PackageManager</code> command, search for <code>Robots</code>.</li>
<li>Restart <strong>Rhino</strong> and open <strong>Grasshopper</strong>. There should be a new tab in <strong>Grasshopper</strong> named <code>Robots</code>.</li>
<li>Install a robot library by clicking on the <code>Libraries</code> button of a <code>Load robot system</code> component.
<blockquote>
<p>The robots from the library should appear in a <strong>value list</strong> connected to a <code>Load robot system</code> component.</p>
</blockquote>
</li>
</ol>
<h2><a id="user-content-workflow" class="anchor" aria-hidden="true" href="https://github.com/visose/Robots/wiki#workflow"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Workflow</h2>
<p>The basic Grasshopper workflow:</p>
<ol>
<li>Select your robot model using the <code>Load robot system</code> component.
<blockquote>
<p>Install a robot library if you haven't by clicking on the <code>Libraries</code> button.</p>
</blockquote>
</li>
<li>Define your end effector (TCP, weight, and geometry) using the <code>Create tool</code> component.</li>
<li>Create a flat list of targets that define your tool path using the <code>Create target</code> component.</li>
<li>Create a robot program connecting your list of targets and robot model to the "Create program" component.</li>
<li>Preview the tool path using the "Simulation" component.</li>
<li>Save the robot program to a file using the "Save program" component.
 If you're using a UR robot, you can also use the "Remote UR" component 
to stream the program through a network.</li>
</ol>
<h2><a id="user-content-adding-a-custom-robot" class="anchor" aria-hidden="true" href="https://github.com/visose/Robots/wiki#adding-a-custom-robot"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Adding a custom robot</h2>
<p>Visit the <a href="https://github.com/visose/Robots/wiki/Robot-libraries">robot libraries</a> section for instructions on how to add your own robot cells.</p>
<h2><a id="user-content-coordinate-systems" class="anchor" aria-hidden="true" href="https://github.com/visose/Robots/wiki#coordinate-systems"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Coordinate systems</h2>
<p>As with Rhino, the plugin uses a right-handed coordinate system. The main coordinate systems are:</p>
<ul>
<li>
<strong>World coordinate system:</strong> It's the Rhino document's 
coordinate system. Cartesian robot targets are defined in this system. 
They're transformed to the robot coordinate system during 
post-processing.</li>
<li>
<strong>Robot coordinate system:</strong> Used to position the robot in 
reference to the world coordinate system. By default, robots are place 
in the world XY plane. The X axis points away from the front of the 
robot, the Z axis points vertically.</li>
<li>
<strong>Tool coordinate system:</strong> Used to define the position and
 orientation of the TCP relative to the flange. The Z axis points away 
from the flange (normal to the flange), the X axis points downwards.</li>
</ul>
<p><img src="https://github.com/visose/Robots/raw/master/docs/Images/coordinate%20system.png" alt="Coordinate systems"></p>
<h2><a id="user-content-units" class="anchor" aria-hidden="true" href="https://github.com/visose/Robots/wiki#units"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Units</h2>
<p>The plugin always uses the same units irrespective of the robot type or document settings.</p>


Quantity | Unit
-- | --
Length | Millimeters
Angle | Radians
Weight | Kilograms
Time | Seconds
Linear speed | Millimeters per second
Angular speed | Radians per second


<h2><a id="user-content-uploading-the-program-to-a-robot" class="anchor" aria-hidden="true" href="https://github.com/visose/Robots/wiki#uploading-the-program-to-a-robot"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Uploading the program to a robot</h2>
<p>Most robot controllers from ABB, KUKA and UR support uploading a 
program through a USB port. Use the "Save program" component to create a
 file of the program and copy it to a USB drive. Use this method if your
 controller doesn't have network support.</p>
<p>The fastest way is to upload the program through a network 
connection. If you use a LAN cable to directly connect your PC to a KUKA
 or UR controller, you'll need to know the IP of the controller and 
assign an IP manually to your PC in your network adapter settings. ABB 
controllers (IRC5) include a DHCP server, so you don't need to set an IP
 address. If you use a router with DHCP server to connect to KUKA or UR 
controllers, you can set both the IP of your PC and controller to 
automatic. The following is the currently preferred upload method for 
each robot manufacturer (more integration of the upload process within 
Grasshopper is planned):</p>
<h4><a id="user-content-kuka" class="anchor" aria-hidden="true" href="https://github.com/visose/Robots/wiki#kuka"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h4><h4>KUKA</h4>
<ol>
<li>KUKA controllers run on top of Windows. Create a shared folder in 
the controller as you would in a Windows PC. You'll need to know the 
username and password to access the shared folders (the default username
 and password depend on the controller version).</li>
<li>In Grasshopper, use the "Save program" component and set the folder path to point to the shared folder.</li>
<li>Use the pendant to copy the program from the shared folder to the program folder to be able to select it.</li>
</ol>
<h4><a id="user-content-ur" class="anchor" aria-hidden="true" href="https://github.com/visose/Robots/wiki#ur"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h4><h4>UR</h4>
<ol>
<li>If the program is not very long, use the "Remote UR" component to 
establish an TCP connection to the controller. You can then stream the 
program to the controller directly from Grasshopper.</li>
<li>If the program is long, or you want to upload multiple files, you 
can use an FTP client (that supports a secure connection) to upload the 
program.</li>
</ol>
<h4><a id="user-content-abb" class="anchor" aria-hidden="true" href="https://github.com/visose/Robots/wiki#abb"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h4><h4>ABB</h4>
<p><strong>With the Remote component</strong></p>
<ol>
<li>You can use the <code>Remote</code> component directly from Grasshopper to upload, load and optionally run the program on the controller.
<blockquote>
<p>You'll need to install the <a href="https://forums.robotstudio.com/discussion/10677/robot-communication-runtime-6-06-01-sp1-is-available-for-download" rel="nofollow">Robot Communication Runtime</a> if you don't have RobotStudio installed.</p>
</blockquote>
</li>
</ol>
<p><strong>With Robot Studio</strong></p>
<ol>
<li>In Grasshopper, use the save program component to create a folder containing the ABB RAPID program.</li>
<li>Install <a href="http://new.abb.com/products/robotics/robotstudio/downloads" rel="nofollow">RobotStudio</a> (you can use the free version).</li>
<li>Open RobotStudio and click on "Online" and then "One click connect".</li>
<li>Switch to the controller tab and click on file transfer.</li>
<li>Copy the folder generated by the robots plugin to the HOME folder of the controller (do not rename the folder or files).</li>
<li>If the controller is in manual mode, click on "Request Write Access"
 button in the ribbon. You'll need to acknowledge in the pendant.</li>
<li>On the left-hand side, expand the RAPID tab, delete any modules loaded on the current robot (T_ROB1).</li>
<li>Right click on T_ROB1, select load module from controller and load the first module inside the program folder.</li>
</ol><!--EndFragment-->
</body>
</html>Robots

Robots is a Grasshopper plugin for programming and simulating ABB, KUKA, UR and Staubli robots. Special care is taken to have feature parity between all manufacturers and have them behave as similar as possible. The plugin can also be used as a .NET library to create robot programs through scripting inside Rhino (using Python, C# or VB.NET). Advanced functionality is only exposed through scripting.
Prerequisites

    Rhinoceros 3D version 7 (Win or Mac)
    .NET Framework 4.8 in Windows

Upgrading from an older version

    Delete Robots.gha and Robots.dll from the Grasshopper Components folder.

        Applies when upgrading from versions older than 1.0.0

    The existing libraries in your documents folder will take preference over installed libraries. Check the [robot libraries](https://github.com/visose/Robots/wiki/Robot-libraries) section.

        Applies when upgrading from versions older than 1.1.0

Installation

    Install in Rhino 7 using the _PackageManager command, search for Robots.
    Restart Rhino and open Grasshopper. There should be a new tab in Grasshopper named Robots.
    Install a robot library by clicking on the Libraries button of a Load robot system component.

        The robots from the library should appear in a value list connected to a Load robot system component.

Workflow

The basic Grasshopper workflow:

    Select your robot model using the Load robot system component.

        Install a robot library if you haven't by clicking on the Libraries button.

    Define your end effector (TCP, weight, and geometry) using the Create tool component.
    Create a flat list of targets that define your tool path using the Create target component.
    Create a robot program connecting your list of targets and robot model to the "Create program" component.
    Preview the tool path using the "Simulation" component.
    Save the robot program to a file using the "Save program" component. If you're using a UR robot, you can also use the "Remote UR" component to stream the program through a network.

Adding a custom robot

Visit the [robot libraries](https://github.com/visose/Robots/wiki/Robot-libraries) section for instructions on how to add your own robot cells.
Coordinate systems

As with Rhino, the plugin uses a right-handed coordinate system. The main coordinate systems are:

    World coordinate system: It's the Rhino document's coordinate system. Cartesian robot targets are defined in this system. They're transformed to the robot coordinate system during post-processing.
    Robot coordinate system: Used to position the robot in reference to the world coordinate system. By default, robots are place in the world XY plane. The X axis points away from the front of the robot, the Z axis points vertically.
    Tool coordinate system: Used to define the position and orientation of the TCP relative to the flange. The Z axis points away from the flange (normal to the flange), the X axis points downwards.

Coordinate systems
Units

The plugin always uses the same units irrespective of the robot type or document settings.
Quantity 	Unit
Length 	Millimeters
Angle 	Radians
Weight 	Kilograms
Time 	Seconds
Linear speed 	Millimeters per second
Angular speed 	Radians per second
Uploading the program to a robot

Most robot controllers from ABB, KUKA and UR support uploading a program through a USB port. Use the "Save program" component to create a file of the program and copy it to a USB drive. Use this method if your controller doesn't have network support.

The fastest way is to upload the program through a network connection. If you use a LAN cable to directly connect your PC to a KUKA or UR controller, you'll need to know the IP of the controller and assign an IP manually to your PC in your network adapter settings. ABB controllers (IRC5) include a DHCP server, so you don't need to set an IP address. If you use a router with DHCP server to connect to KUKA or UR controllers, you can set both the IP of your PC and controller to automatic. The following is the currently preferred upload method for each robot manufacturer (more integration of the upload process within Grasshopper is planned):
KUKA

    KUKA controllers run on top of Windows. Create a shared folder in the controller as you would in a Windows PC. You'll need to know the username and password to access the shared folders (the default username and password depend on the controller version).
    In Grasshopper, use the "Save program" component and set the folder path to point to the shared folder.
    Use the pendant to copy the program from the shared folder to the program folder to be able to select it.

UR

    If the program is not very long, use the "Remote UR" component to establish an TCP connection to the controller. You can then stream the program to the controller directly from Grasshopper.
    If the program is long, or you want to upload multiple files, you can use an FTP client (that supports a secure connection) to upload the program.

ABB

With the Remote component

    You can use the Remote component directly from Grasshopper to upload, load and optionally run the program on the controller.

        You'll need to install the [Robot Communication Runtime](https://forums.robotstudio.com/discussion/10677/robot-communication-runtime-6-06-01-sp1-is-available-for-download) if you don't have RobotStudio installed.

With Robot Studio

    In Grasshopper, use the save program component to create a folder containing the ABB RAPID program.
    Install [RobotStudio](http://new.abb.com/products/robotics/robotstudio/downloads) (you can use the free version).
    Open RobotStudio and click on "Online" and then "One click connect".
    Switch to the controller tab and click on file transfer.
    Copy the folder generated by the robots plugin to the HOME folder of the controller (do not rename the folder or files).
    If the controller is in manual mode, click on "Request Write Access" button in the ribbon. You'll need to acknowledge in the pendant.
    On the left-hand side, expand the RAPID tab, delete any modules loaded on the current robot (T_ROB1).
    Right click on T_ROB1, select load module from controller and load the first module inside the program folder.
