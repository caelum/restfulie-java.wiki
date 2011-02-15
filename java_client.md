# Java client

## Entry points
	
Entry points are commonly defined through a resource retrieval or creation request. Restfulie allows you to use both type of entry points through its API.

### Resource retrieval entry point

Most systems will create a request retrieval entry point, which can be accessed as:

Response response = Restfulie.at('http://localhost:3000/cities/5').get();
City city = response.getResource();

After that, the xml tree can be accessed and links followed. A typical city hypermedia file would be:

<pre>
&lt;city>
	&lt;name>Sao Paulo&lt;/name>
	&lt;population>
		&lt;size>18000000&lt;/size>
		&lt;growth>10&lt;/growth>
	&lt;/population>
	&lt;link rel="next_largest" href="http://localhost:3000/cities/18" />
&lt;/city>
</pre>

The information can be retrieved through the usual method invocations:

<pre>
System.out.println(city.getName());
System.out.println(city.getPopulation().getSize());
System.out.println(city.getPopulation().getGrowth());
</pre>

And links can be followed as:

<pre>
Link link = resource(city).getLink("next_largest");
</pre>

Note that the client application knows what the <b>rel</b> attribute <b>next_largest</b> means, but does not know what it's value stands for (Rio de Janeiro).

### Acessing the web response

In this case, you can access the http response through <b>response</b>, i.e.:

<pre>
Response response = Restfulie.at('http://localhost:3000/cities/5').get()
System.out.println.("Response code" + response.getCode());
</pre>

### Parsing a web response

 The return of such <b>web_response</b> method is an object of <i>Restfulie::Client::HTTPResponse</i> and allows you to access methods to check whether the request was successful or any other group of response codes:
<pre>
	Response response = Restfulie.at('http://localhost:3000/cities/5').get();
	puts "Response code #{city.web_response.is_successful?}"
	puts "Response code #{city.web_response.is_client_error?}" do we have it in java?
</pre>

### Resource creation entry point

If your server defines an entry point related to a resource creation, you can use the <b>create</b>	method as:

<pre>
Response response = Restfulie.at('http://localhost:3000/cities').post(city);
City city = response.getResource();
</pre>

Note that <b>city</b> seems to be the result of following a 201 response to its given Location header.