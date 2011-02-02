<div style=""width:336px; background-position: -6px 0; background-repeat: no-repeat: dysplay:block; position:absolute
src="http://shared2.pragprog.com/images/covers/190x228/achbd.jpg">

</div>
![restfulie](http://restfulie.caelumobjects.com/images/restfulieSprites-trans.png)

# Getting started

Suppose you have an uri (entry point) that returns an xml representing an order you have made. The Xml have two hypermedia links to be consumed. If you wanna pay for the order, you have to make an POST request to the link returned or and DELETE request canceling it.

The xml would be as follow:

<order xmlns:atom="http://www.w3.org/2005/Atom">
	<name>rails training</name>
	<description>REST training</description>
	<price>512.45</price>
        <atom:link rel="cancel" href="http://www.caelum.com.br/orders/1" />
	<atom:link rel="payment" href="http://www.caelum.com.br/orders/1/payment" />
</order>


What we need to do is use Restfulie to make the request, informing the entry point.

<pre>
  Response response = Restfulie.at("http://caelum.com.br/orders/1").accetp("application/xml").get();
  Order order = response.getResource();
  resource(order).getLink("payment").follow().post(new Card(444));
</pre>