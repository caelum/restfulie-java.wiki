# Content negotiation

## What is content negotation?

REST clients know how to deal with several different media types, for instance application/xml and application/opensearchdescriptor+xml. Being so, when requesting something to your service, a client tells which media types it is capable of understand so the service provides the best fit between the ones both of them are capable of handling.

![Content negotiation](http://farm5.static.flickr.com/4105/5410725778_fe7eac4422_b.jpg)

Content negotiation is the key concept that allows services to change their links to other parts of other systems while not breaking compatibility with their consumers (clients).

Because the new linked services supports a set of media types that so does your client, changes can be made and nothing breaks. 

<h3>Client side content negotiation</h3>
	
<p>By default, all Restfulie client requests will not add anything to the Accept header so the server is free to provide the representation using any media type:</p>

<pre>
Response response = Restfulie.at('http://myhotels.caelum.com/1').get();
Hotel hotel = reponse.getResource();
System.out.println(hotel.getName());
</pre>

<p>By executing the above code, the client is unaware of which media type was used. Typical clients <b>will</b> notify its client API (Restfulie) which media types it is capable of handling. The following source code shows how to add the Accept header with the json option:</p>

<pre>
        //The accept method put the media type on the request header, informing the server about which type it can handle
	Response response = Restfulie.at("http://myhotels.caelum.com/1").accept("application/json").get()
	// print the media type used to produce the response
	System.out.println(response.getHeaders("Content-type"));

	Hotel hotel = reponse.getResource();
	System.out.println(hotel.getName());
</pre>

<p>The client can also use the 'Content-type' http reader to communicate with the server about the media type which the the information been sent is represented.</p>

<pre>
Card card = new Card(4444);
// The as() method will set the content type of the information been sent, this example sent the card as an xml  
// but expect an anwser as json
Response response = Restfulie.at("http://myhotels.caelum.com/1").as("application/xml").accept("application/json").post(card)
</pre>

<p>If both Content-type and Accept must be informated as above, and with the same representation, you can use
the handling() method as a shortcut for it.</p>
<pre>
	Card card = new Card();
	// The handling() method will add application/xml for both Accept/Content-type header	
	Response response = Restfulie.at("http://myhotels.caelum.com/1").handling("application/xml").post(card)
	// print the media type used to produce the response
	System.out.println(response.getHeader("Content-type"));
</pre>


<h3>Media types supported</h3>

<p>Currently Restfulie Java supports the default xml and json representations. 

<h3>Custom media types on the client side</h3>

	<p>dunno what to write yet</p>


<h3>Unnacepted</h3>

<p>If the service does not understand the media type sent, it will return a 406 Unaccepted response. The client is responsible for checking the response status and act accordingly.</p>

<p>Restfulie goes ahead and provides something more. The ConnegWhenUnaccepted feature allows your clients to retry a request if the service did not accept the media type you tried to send.</p>

<p>The client will automatically check if any of the media types supported by the service (through the Accept response header) is supported by the client itself, if so, it will re-send the response using the new media type.</p>

<p>Look at the features <a hred="https://github.com/caelum/restfulie-java/wiki/Features">page</a> for more details.</p>