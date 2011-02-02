Care about using the web for real? Wanna write java clients to consume hypermedia links?
Here is how to do it with Restfulie java implementation.

h1. Getting started

Suppose you have an uri (entry point) that returns an xml representing an order you have made. And that XML have hypermedia links for us to pay or cancel the Order. The xml would be as follow:
<order xmlns:atom="http://www.w3.org/2005/Atom">
	<name>rails training</name>
	<description>REST training</description>
	<price>512.45</price>
        <atom:link rel="cancel" href="http://www.caelum.com.br/orders/1" />
	<atom:link rel="payment" href="http://www.caelum.com.br/orders/1/payment" />
</order>

All we have to is use Restfulie to make the request, informing the entry point.

