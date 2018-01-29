This page describes how _null_ value is processed during serialization and deserialization.

## Why

The fields declared in the class ale always mandatory in the XML file, except when marked with @XmlOptional, @XmlIgnored attributes, or when skipped due to settings exclude regex definitions. When you need to represent that the field has _null_ value, it still must be present in the XML file. 

## How

To define that specific field has _null_ value, it must contain a string defined in settings as _null string_. The default value is <code>(null)</code>. This string must be as a value of attribute, like
<pre>
&lt;person name="John" surname="Doe" emptyAttribute="(null)" /&gt;
</pre>
or as a text of xml-element, like
<pre>
&lt;person name="John" surname="Doe"&gt;
  &lt;emptyElement&gt;
    (null)
  &lt;/emptyElement&gt;
&lt;/person&gt;
</pre>

To use different _null string_ adjust the string in the serializer settings using the property <code>nullString</code>, like

<pre>
Settings settings = new Settings();
settings.setNullString("--null--");
</pre>