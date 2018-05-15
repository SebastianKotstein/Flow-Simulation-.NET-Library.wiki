<h1>Worker</h1>
<p align="justify">
Workers are the actual executors and processors doing the work, whereas a Processor represents a processing step or a workstation where the Workers process the working packages (Bundles). Multiple Workers can be assigned to a Processor (1 to N relationship) for doing work. Commonly, the incoming work packages (Bundles) are buffered in queues (see Chapter X), until they are grabbed and processed by the assigned Workers. Each Worker is triggered by the external clock signal (commonly forwarded by the underlying Processor by calling the Update(long) method) and maintains its own state. There are four states defined:
<ul>
<li><b>Idle:</b> The Worker is idling and waits for the next Bundle in the input buffer.</li>
<li><b>Busy:</b> The Worker is currently processing one or multiple Bundles (the number depends on the implementation).</li>
<li><b>Paused: </b> The Worker has been manually paused by calling Pause(). </li>
<li><b>Blocked: </b> The Worker cannot continue to process one or multiple Bundles due to missing resources.</li>
</ul><br>
There are two methods <code>Continue()</code> and <code>Pause()</code> for changing the state from outside of the class. Pause() pauses the current work and the Worker would only continue to process the current Bundle(s) or to grab new Bundles as soon as Continue() is called. All other states are maintained by each Worker itself. As a result, a Worker does not need to be supplied with work if the processing of a Bundle has been finished, but automatically checks the input buffer for further Bundles with each Update(long). Additionally, each instance of Worker should have its own identifier.
The following section introduces two special types of Workers as well as a generic (abstract) Worker the special types of Worker base on.
</p>
