## Hypermedia representations

A Restful application should support hypermedia content, and following this constraint, a typical resource representing an order in xml would add controls (links or forms) so clients can navigate through your service protocol (in this case, make a payment):

	<order xmlns:atom="http://www.w3.org/2005/Atom">
		<name>rails training</name>
		<description>REST training</description>
		<price>512.45</price>price>
		<atom:link rel="self" href="http://www.caelum.com.br/orders/1" />
		<atom:link rel="payment" href="http://www.caelum.com.br/orders/1/payment" />
	</order>

Here the order is represented through a typical application/xml file, but it has something extra: controls that allows clients to decide what to do next.
Or an <b>example</b> of a valid json representation with hypermedia:

<pre>
{ "order" : {
		"name" : "rails training",
		"description" : "rest training",
		"price" : "512.45"
		"links" : {
			"link" : { "rel" : "self", "href" : "http://www.caelum.com.br/orders/1"},
			"link" : { "rel" : "payment", "href" : "http://www.caelum.com.br/orders/1/payment"}
		}
	}
}
</pre>

Last of all, one could add the links on the Link header of the http response:

`<%= html 'Link: <http://www.caelum.com.br/orders/1>; rel="self", <http://www.caelum.com.br/orders/1/payment>; rel="payment"' %>`

## Server side
Restfulie server side is provided through the VRaptor an simple and expressive MVC framework .
This is a simple example how to make your controls available to your resource consumers. First configure your controller to respond to the media types you want to support, for example xml, json and atom:

<pre>
@Resource
public class OrdersController {

    private Result result;

    public OrdersController(Result result){
      this.result = result;
    }

    public void show(Long id){
       Order order = new OrderDAO().load(id);
       // you could choose json() also
       result.use(json()).from(order).serialize();
    }

}

</pre>

VRaptor will use XStream to serialize the order object in such representation. Although XStream can easily generate it for us with any further configuration, our object need to implement the HypermediaResource interface so that it can configure the hypermedia links.

<pre>
public class Order implements HypermediaResource {

       private Long id;
       private String name;
       private String description;
       private Double price;

       //getters and setters

        public void configureRelations(RelationBuilder builder) {
             builder.relation("self").uses(OrdersController.class).show(id);
             builder.relation("payment").uses(OrdersController.class).payment(id);
	}
}
</pre>

## Client side

If you use Restfulie to access such a resource, there will be one entry point and all it's interactions will be driven by hypermedia links:<br/><br/>
	
<pre>

	//gettin an instance of restfulie
	Restfulie restfulie = Restfulie.custom();
	//It will register the Order class on the XML media type, so that it will be able to convert it.
	restfulie.getMediaTypes().register(new XmlMediaType().withTypes(Order.class))
	
	//retrieves the resource through GET: the entry point
	Response response = restfulie.at("entry point").accept("application/xml").get();
	//the resource method understand the xml and return the Order object previous registered	
	Order order = response.getResource();
	
	//print the order price
	System.out.println(order.getPrice());
	
	//send a post request to create a payment
	Payment payment = new Payment(new Card(444), new Amount(order.getCost()));
	resource(order).link("payment").follow().post(payment);
	
	//send a delete request to cancel the order
	resource(order).link("cancel").follow().delete();
</pre>

This should be all. Requesting the order with the header Accept or the extension xml should get you back a hypermedia supported xml file. With the json and atom versions everything should work accordingly.
	
By now you should be able to put your resources online and hypermedia-link them whenever they make sense. Do not forget to use hypermedia controls to notify your client the URIs to use for creating and updating content too, as with the payment example above.
