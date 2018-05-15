<h1>Processor & Connector</h1>
<p align="justify">
An intralogistic process consists of multiple individual processing steps which are linked to each other forming a sequence of steps. This library offers a set of classes which are used to model such a sequence of steps. Furthermore, the library distinguishes between processing steps, so-called Processors or Filters, and Connectors or Pipes for linking the processing steps. Both categories are represented by several classes – some of them are kept generic (i.e. abstract) such that individual requirements can be implemented.
</p>

<h2> Processor</h2>
<p align="justify">
A Processor (or also known as Filter) represents a single processing step where a working package (i.e. a Bundle) is processed. An instance of Processor (or its sub types) is commonly linked to a variable number of Workers which are executing the job of the Processor. Thus, a Processor can be seen as a workstation for a defined process step rather than as a process step itself, since the assigned workers do the actual processing job. A Processor receives a clock signal, since as in a real assembly line, this clock signal triggers the execution and determines how fast a Bundle is processed. These clock signals are called ticks and the durations for processing are defined in ticks. A Bundle whose processing time has been set to 50 ticks, will therefore remain for 50 clock signal updates (i.e. 50 ticks) until the processing is completed and it is forwarded to the next step. The number of Bundles that are processed simultaneously depends on the implementation of the Processor, the implementation of the assigned Workers as well as the number of Workers. 
In the following sections three types of supported Processors are introduced.
</p>

<h3>Simple Processor</h3>
<p allign="justify">
As the name implies, the Simple Processor is the simplest form of implementing a Processor. The actual processing step is not further specified, but delegated (i.e. out-sourced) directly to the assigned Workers. From a technical point of view, this means that the Simple Processor has a list of assigned workers including methods for maintaining them. The clock signal is forwarded by calling the Update(long) method of each assigned Worker (in the same order as they are assigned in the list). Moreover, the Simple Processor has an input buffer for incoming Bundles waiting for processing. If a Worker is in idle state (e.g. it has just finished processing its last Bundle and has nothing to do), the Worker takes the longest waiting Bundle (first in first out principle) out of the input buffer for processing.
<br><br>
<b>Example:</b><br>
An instance of a Simple Processor can be used to simulate a scanning process. Each incoming Bundle represents a shipment containing 100 Entity objects which should be scanned. The scanning process takes 5 ticks per Entity respectively 500 ticks per shipment. Two Workers are assigned to this instance of Simple Processor; each Worker can process one shipment at the same time. At the beginning of the simulation, 7 shipments with 100 Entity objects each are placed in the input buffer. The following table X shows the workload of the workers at a specific time (in ticks).
</p>
<h3>(Abstract) Processor</h3>
<p allign="justify">
In comparison to the Simple Processor, this library provides also a more generic, abstract version of a Processor. Similar to the Simple Processor it contains a list of assigned Workers (including methods for maintaining them) as well as an input buffer for incoming Bundles, but the Update(long) method is unimplemented (i.e. abstract) such that individual requirements for a processing step can be implemented.
</p>
<h3>Repository</h3>
<p allign="justify">
From a technical point of view, a Repository is neither a Processor nor a Connector. It has more in common with a Processor than a Connector. A Repository consists only of an input buffer without any mechanism for receiving clock signals nor managing any workers. Bundles can be stored in this input buffer and taken out manually by another component/step.
<br><br>
<b>Usage:</b><br>
An instance of Repository can be used as a sink of a flow or as a clock-independent cache.
</p>

<h3>Implementation</h3>
<p allign="justify">
The implementation of the processing part encompasses two interfaces and tree classes which are explained in the following section:
<br><br>
<b>IUnit:</b><br>
The root type for all Processors as well as Connectors is IUnit. The IUnit interface defines the method In(Bundle) for inserting a Bundle object into the Processor (or Connector) and methods for setting/getting the successor which is an instance of IUnit as well. This means that implemented instances of IUnit (e.g. a Simple Processor or a Router) can be linked to each other using the Successor property regardless of the sub type of the instance. Furthermore, a Bundle object is passed to a Processor or Connector by calling its In(Bundle) method.
<br><br>
<b>IFilter:</b><br>
The interface IFilter extends the defined methods of IUnit (and therefore extends IUnit) by defining further methods being relevant for the management of underlying Workers. 
<br><br>
<b>Processor:</b><br>
The abstract class Processor implements the Worker management methods defined in IFilter as well as the methods for setting/getting the successor and the In(Bundle) method defined in IUnit. In(Bundle) puts a Bundle object into the input buffer which is an attribute type of Queue<Bundle>. The size of the input buffer can be limited by setting InputBufferLimit. If this limit is exceeded at runtime, a InputBufferOverflowException is thrown. With Take() and Take(int) the input buffer can be dequeued by taking the longest waiting Bundle(s) out of the queue. The Workers are stored in a list being encapsulated by the Worker management methods implemented in this class and originally defined in IFilter.
Only the methods Update(long), Count() and EntityCount() are remain unimplemented (abstract) since this class is a generic representation and base class for any kind of processing steps (see chapter (Abstract) Processor).
<br><br>
<b>SimpleProcessor:</b><br>
SimpleProcessor inherits from Processor and implements the three methods Update(long), Count() and EntityCount(). As already described in chapter X, SimpleProcessor is the simplest form of implementing a Processor. The clock signal which is received by calling the Update(long) method is directly forwarded to the stored Workers by calling their Update(long) methods (in the same order as the Workers are stored in the list). Count() returns the number of Bundles which are currently processed by all contained Workers and EntityCount() the sum of all underlying Entity objects stored in these processed Bundles.
<br><br>
<b>Repository:</b><br>
Repository implements the methods defined in IUnit but not those methods of IFilter or Processor since Repository does not have any Worker nor a mechanism for receiving a clock signal. Moreover, the methods for setting and getting a successor, which are defined in IUnit are not implemented (a NotImplementedException will be thrown if these methods are called), since a Repository has no successor. The class contains only an attribute for storing Bundles in a queue (FIFO) encapsulated by methods for inserting (In(Bundle)), taking and counting Bundles.
</p>




