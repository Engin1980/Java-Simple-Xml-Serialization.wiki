This article describes the brief usage of the project for XML file reading into objects.

# Table of Content
* [Prerequisities](#pre) - explains content of XML file and required classes
* [Basic initialization](#init) - explains how default _settings_ and _xml-serializer_ is created
  * [Custom settings](#sett) - how custom settings are specified for _xml-serializer_
* [Managing lists](#lsts) - How lists are managed in deserializatin - __important!__
  * [List items as sub-types of supertype](#inhList) - how list can contains element of different type
* [Custom value parsing](#custValPars) - how custom value parsing into specific type can be used

<h1 id="pre"> Prerequisites</h1>

The XML file will have following content.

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

<h1 id="init">Basic initialization</h1>

For the parsing, we need only 3 things:
* path to XML file which will be used as a data source,
* target object into which the data will be filled in (this is different from the common serialization, where this object is created during deserialization),
* instance of <code>XmlSerializer</code> class.

<pre>
// input file name
String FILE_NAME = "C:\\Users\\...\\model2.xml";

// serializer initialization
XmlSerializer ser = new XmlSerializer();

// creating target object
Database db = new Database();

// and invoking the deserialization
ser.fillObject(FILE_NAME, db);
</pre>

<h2 id="sett">Adjusting custom settings</h2>

However, in most cases, the serialization process needs to be adjusted. To do so, you will need to create and set _settings_ object and then pass it to a <code>XmlSerializer</code> constructor.

<pre>
// settings intialization
Settings settings = new Settings();

// serializer initialization
XmlSerializer ser = new XmlSerializer(settings);
</pre>

<h1 id="lsts">Managing lists</h1>
In Java, all generic declarations in lists are removed during compilation (Java uses "generic type erasure"). Therefore, it is not possible to detect what is the correct type of the objects loaded into the list. Therefore, you must specify the valid items type for each list. Remember, as all the deserialization is done during run-time, there is no type check and all responsibility is on the programmer. When this mapping is not done, the deserialization will raise an exception. This mapping must be done for all lists in the program.

To specify the mapping between list of some java class and its xml-list-element, you need to create an instance of <code>XmlListMappingClass</code>, like:
<pre>
XmlListMappingClass map = new XmlListMappingClass(LST_ELM, TYPE)
</pre>
where
* <code>LST_ELM</code> is the string representing the label of the node representing list containing elements,
* <code>TYPE</code> is specification of the class (type) which is used to instantiate elements of list.

In our tutorial, the <code>Database</code> class has field-list <code>persons</code>. In XML, this list-field is stored in element <code>database/persons</code>, where each subelement of &lt;persons&gt; represents one item in the list. Using following code we ensure that such subelement will be mapped into <code>Person</code> class:
<pre>
settings.getListItemMapping().add(
  new XmlListItemMapping("persons", Person.class)
);
</pre>
Exactly to say, in our XML file, all elements inside any "persons" element which is mapped to list will be mapped into Person class.

<h2 id="inhList">List items as sub-types of supertype</h2>

Sometimes you may need to fill a list with items of different types. In our case, a phone number may be either a mobile phone or home phone. The first point is that those items must differ in element name in the list - see &lt;phones&gt; of the first person in the XML file.
Second part follows the previous section - as phones is the list, there must exist a mapping for this list defining which class instances will be used. In our case, there will be two possibilities
* elements named &lt;mobilePhone&gt; will be mapped into <code>MobilePhone</code> class,
* elements named &lt;homePhone&gt; will be mapped into <code>HomePhone</code> class.

Therefore we will have to use another overload of the constructor of <code>XmlListItemMaping</code> class by adding middle parameter defining the name of the item-subelement.

<pre>
settings.getListItemMapping().add(
    new XmlListItemMapping("phones", "homePhone", HomePhone.class)
);
settings.getListItemMapping().add(
    new XmlListItemMapping("phones", "mobilePhone", MobilePhone.class)
);
</pre>


<h1 id="custValPars">Custom value parsing</h1>

In some cases, you may need to define own parsing of some kind of let-say "value-type", like color, date, time, etc., which are typically saved as string attribute (like "2015-04-23" for date) but in the code they are represented by a class.

For this case, when value is set in the xml-attribute or as a value of xml-element, you will need to create custom implementation of <code>IValueParser</code> interface, like:

<pre>
<public class JavaTimeLocalDateValueParser implements IValueParser<java.time.LocalDate> {
  
  private final java.time.format.DateTimeFormatter formatter;

  /**
   * Creates instance with custom date-time format pattern.
   * @param format
   */
  public JavaTimeLocalDateValueParser(String format) {
    if (format == null) {
        throw new IllegalArgumentException("Value of {format} cannot not be null.");
    }
    
    this.formatter = DateTimeFormatter.ofPattern(format);
  }

  @Override
  public String getTypeName() {
    return java.time.LocalDate.class.getName();
  }

  @Override
  public LocalDate parse(String value) {
    
    LocalDate ret;

    try {
      ret =
          LocalDate.parse(value, formatter);
    } catch (Exception ex){
      throw new XmlSerializationException("Failed to parse value '%s' using formatter type '%s' ('%s').",
          value,
          this.formatter.getClass().getName(),
          this.formatter.toString()
          );
    }
    
    return ret;
    
  }
}
</pre>

Such class will provide parsing from the String into requested type using <code>parse(..)</code> method. We strongly reccomend to use exception handling during the process for easy debugging!

Then, custom parser must be added into list of custom parsers of the settings object:

<pre>
settings.getValueParsers().add(
  new JavaTimeLocalDateValueParser("yyyy-MM-dd")
);
</pre>