# FAQ

[[What is tapestry5-jquery ?]]

## What is tapestry5-jquery project ?
It is a project based on the awesome java web framework named [Tapestry 5](http://tapestry.apache.org/).
Tapestry 5 is a component oriented framework. So it comes with [many front components](http://tapestry.apache.org/current/tapestry-core/ref/) you can use to build web applications. Many of those components are "dynamic" and runs javascript code on the client browser.
Tapestry's javascript stack [was written in 2006](http://tapestryjava.blogspot.com/2011/03/rethinking-javascript-in-tapestry-53.html) with Prototype, when this js framework was popular.
But today, jQuery has become "the js framework to use".
So tapestry5-jquery project aims at replacing the prototype based javascript layer by a wonderful jquery based layer.
All the default tapestry's components and mixins have been reimplemented with jquery and exclusive new components and mixins are being created with jquery.

## Can I use all the default components and mixins included "by default" in tapestry ?
**Yes !** They all have been reimplemented.
So you can use them as you did before.
Exceptions for autocomplete and palette, which have to be used with the "jquery" namespace :

```
<t:form>
	<t:jquery.autocomplete />
	<t:submit />
</t:form>
```

Or you can even map the 'j' namespace with the jquery library :

```
<html xmlns:t="http://tapestry.apache.org/schema/tapestry_5_1_0.xsd"
  xmlns:p="tapestry:parameter"
  xmlns:j="tapestry-library:jquery">
 <t:form>
     <j:palette />
     <t:textfield t:mixins="jquery/autocomplete" ... />
     <t:submit />
 </t:form>
 </html>
```

