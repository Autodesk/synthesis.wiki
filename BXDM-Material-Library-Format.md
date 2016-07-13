This is an XML-based format designed to store information for all the visual materials used on the robot. It doesn't hold any physical properties such as density. In the BXDA files, zero-based IDs are used and resolved into defined material names.

### The Specification DTD

    <!ELEMENT bxdm (material*)>
    <!ATTLIST bxdm name CDATA #REQUIRED>
    
    <!ELEMENT material (diffuse, specular, transparency, intensity)>
    <!ELEMENT diffuse (#PCDATA)>
    <!ELEMENT specular (#PCDATA)>
    <!ELEMENT transparency (#PCDATA)>
    <!ELEMENT intensity (#PCDATA)>