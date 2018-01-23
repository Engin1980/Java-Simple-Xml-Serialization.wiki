This article describes the brief usage of the project for XML file reading into objects.

# Table of Content
* [Prerequisities](#pre) - explains content of XML file and required classes
* [Basic initialization](#init) - explains how default _settings_ and _xml-serializer_ is created.

<h1 id="pre"> Prerequisites<h1>

The XMl file will have following content.

<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;database&gt;
    &lt;persons&gt;
        &lt;person name="John" surname="Doe" birthDate="2018-01-20"&gt;
            &lt;address city="Ostrava" street="Stodolni" houseNumber="23/1284" /&gt;
            &lt;phones&gt;
                &lt;homePhone prefix="+420" number="597 493 829" /&gt;
                &lt;mobilePhone prefix="+420" number="594 892 384" /&gt;
            &lt;/phones&gt;
        &lt;/person&gt;
        &lt;person&gt;
            &lt;name&gt;Jane&lt;/name&gt;
            &lt;surname&gt;Doe&lt;/surname&gt;
            &lt;birthDate&gt;2000-12-24&lt;/birthDate&gt;
            &lt;address&gt;
                &lt;city&gt;Bruntál&lt;/city&gt;
                &lt;street&gt;Školní&lt;/street&gt;
                &lt;houseNumber&gt;2&lt;/houseNumber&gt;
                &lt;!-- GPS is optional --&gt;
                &lt;gps latitude="49.9891146" longitude="17.4568346" /&gt;
            &lt;/address&gt;
            &lt;phones&gt;
            &lt;/phones&gt;
        &lt;/person&gt;
    &lt;/persons&gt;
&lt;/database&gt;
</pre>

__Note__ that the first person data are stored mostly using _xml-attributes_ but the second person has data stored mostly using __xml-elements_ with values. The data will be read the same way, so basically:
* primitive and simple types can be stored in xml-attribute or in value of xml-element,
* complex types (classes) can be stored typically only in xml-element with nested xml-attributes or elements,
* both behaviour can be later adjusted by custom value and element parsers.

To fill the data we need classes. (Remark: all the following code listings have <code>package</code>, <code>import</code> and all getters hidden.)
Database class representing the root object is simple. There is not a need to root xml-element have the same name as the class:
<pre>
public class Database {
  private List<Person> persons;
}
</pre>
Class Person represent a person:
<pre>
public class Person {
  private String name;
  private String surname;
  private java.time.LocalDate birthDate;
  private Address address;
  private List<Phone> phones;
}
</pre>
Address class. Note that <code>gps</code> is marked <code>@XmlOptional</code>:
<pre>
public class Address {
  private String city;
  private String street;
  private String houseNumber;
  @XmlOptional
  private Gps gps = null;
}
</pre>
Phone class is abstract and has two descendants. Note that the fields are declared in the superclass but will be read too.
<pre>
public abstract class Phone {
  private String prefix;
  private String number;
}

public class HomePhone extends Phone {
}

public class MobilePhone extends Phone {
}
</pre>
Simple GPS class at the end:
<pre>
public class Gps {
  private double latitude;
  private double longitude;
}
</pre>
## Basic initialization
This is init

# Managing lists
## List items as sub-types of supertype

# Custom value parsing