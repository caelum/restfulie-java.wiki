# Getting started

Suppose you have an uri (entry point) that returns an xml representing an order you have made. The xml have two hypermedia links to be consumed. 
The xml would be as follow:
<order xmlns:atom="http://www.w3.org/2005/Atom">
	<name>rails training</name>
	<description>REST training</description>
	<price>512.45</price>
        <atom:link rel="cancel" href="http://www.caelum.com.br/orders/1" />
	<atom:link rel="payment" href="http://www.caelum.com.br/orders/1/payment" />
</order>

You have two options here, as if you were at an html page with two button submitting for paying or canceling the order.
To pay, it would be an POST request for the uri sending your Card information. To cancel it would be an DELETE request to the uri so the order you be ignored.

When using Restfulie, we are thinking in same way as above. But navigating through the links using an automate process, everything we would be seen on the html page is represented on the xml and we can follow it.

Paying:
<pre>
  //requesting at the entry point, informing the server we are able to process xml representations
  Response response = Restfulie.at("http://caelum.com.br/orders/1").accept("application/xml").get();
  //recovering the order from the xml, it's an unmarshall process that you can have futher details on the wiki content
  Order order = response.getResource();
  //through the resource we can choose between the links options, like paying with the card information
  resource(order).getLink("payment").follow().post(new Card(444));
</pre>

Cancelling:
<pre>
  Response response = Restfulie.at("http://caelum.com.br/orders/1").accept("application/xml").get();
  Order order = response.getResource();
  //the difference from the payment process is that we choose for the cancel link and sent an DELETE request
  resource(order).getLink("cancel").follow().delete();
</pre>

You can have futher details at the wiki contents.