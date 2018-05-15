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
<h2>Delay Worker</h2>
<p align="justify">
A Delay Worker processes a Bundle without modifying it. This means that the Bundle is kept unaltered, but the processing steps takes a predefined period of time (ticks). Hence, it is called Delay Worker, because the Worker just delays the Bundle. Per processing step only one Bundle is processed by one Delay Worker (but multiple Workers can be assigned to Processor for parallel processing). There are two ways how the duration for processing one Bundle can be defined:
<ul>
<li><b>Statically:</b><br> The duration is defined with each Worker and the same for all Bundles being processed by this specific instance of Worker.</li>
<li><b>Dynamically:</b><br> The duration is defined over the header of an incoming Bundle. The Worker reads this header and applies the stored duration. Hence, the duration is dynamic for each instance of Bundle depending on the set header value. Use an Abstract or Static Attribute Setter to set the duration header before passing the Bundle to the underlying Processor.</li>
</ul>
<br>
Regardless of these two ways, it can be specified (with each Worker) whether the duration value is applied for the whole Bundle (i.e. duration per Bundle) or multiplied by the number for underlying Entites (i.e. duration per Entity).
</p>
