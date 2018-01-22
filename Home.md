# Welcome to the Java-Simple-Xml-Serialization wiki!

## Description
The idea is simple. Having a simple xml file, like
<pre>
 &lt;?xml version="1.0" encoding="UTF-8"?&gt;
 &lt;person name="Michal" &gt;
     &lt;surname&gt;Volny&lt;/surname&gt;
     &lt;address&gt;
         &lt;street&gt;Novicka&lt;/street&gt;
         &lt;houseNumber&gt;58&lt;/houseNumber&gt;
         &lt;used&gt;true&lt;/used&gt;
     &lt;/address&gt;
 &lt;/person&gt;
</pre>
... using a simple command to load the values into the simple class ...
<pre>
public class Person {
  private String name;
  public String surname;
  private Address address;
  private List<Phone> phones;
  private List<String> phoneNumbers;
  // getters/setters...
</pre>

The properties are:
* Java class
  * private, internal and public fields are filled, static are ignored
  * fields to be skipped can be marked with _Annotation_
* XML file
 * values can be set as element attributes or as element values
* Parsing
 * as Java forget List generic type during compilation, specific _mapping_ must be defined to clarify what should be a data-type of List and its elements
 * by _mapping_ different list elements might be transformed into different type
 * all classes must contain public parameterless constructor. However, there is a possibility to specify own class responsible for a creation of an instance of a class without such parameter
 * fields can be skipped based on regular expression

For more info follow the documentation How-to.