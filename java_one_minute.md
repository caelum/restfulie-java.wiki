# One minute tutorial

<p>This is a one minute guide to get you going with Restfulie Java.
	As soon as you finish this example you are up to the next guide and then
	move on to the features you want to explore more.</p>
	
## Configuring

## Server side configuration
[Download](http://vraptor3.googlecode.com/files/vraptor-3.3.0.zip) VRaptor blank application, so that you have the server application with all jars configured and ready to start.
After importing the application you have to add an context-param configuration at the web.xml so that hypermedia support is enabled.

  <context-param>
      <param-name>br.com.caelum.vraptor.packages</param-name>
      <param-value>br.com.caelum.vraptor.restfulie</param-value>
  </context-param>
## Server Controller
First we will create a VRaptor controller, on it we will say which uri we may respond, and how will the items be returned.
At this example we will use an class to simulate the database, you can have it at <a href='https://gist.github.com/817769'>Database.java<a/>.
<pre>
   @Resource
   public class ItemsController {
       
        private final Result result;        
        private final Database database;

        public ItemsController(Result result){
           this.result = result;
           this.database = new Database();
        }
        
        @Get
        @Path("/items")
        public void list(){
           result.use(xml()).from(database.getItems()).serialize();
        }

        @Get
        @Path("/items/{id}")
        public void show(Integer id){
           //because list are zero-baed
           Item item = database.getItem(id);
           result.use(xml()).from(item).serialize();
        }

   }
</pre>

Although the controller would generate our xml, it is not aware about the hypermedia links the resource contains.
So we must configure our item object, for it to genereate which hypermedia links must be returned.

## Hypermedia support
<pre>
  public class Item implements HypermediaResource {

    private Integer id;
    private String name;
    private Double price;

    public Item(Integer id, String name, Double price){
       this.id = id;
       this.name = name;
       this.price = price; 
    }

   public void configureRelations(RelationBuilder builder) {
        builder.relation("self").uses(ItemsController.class).show(id);
   }
   }     
</pre>

Try requesting the /items uri on your browser. You'll see an xml like this:

<list>
   <item>
      <id>1</id>
      <name>restfulie-book</name>
      <price>25.0</price>
      <atom:link rel="self" href="http://localhost:8080/mystore/items/1"/>
   </item>
   <item>
      <id>2</id>
      <name>restf in practice</name>
      <price>35.0</price>
      <atom:link rel="self" href="http://localhost:8080/mystore/items/2"/>
    </item>
</list>


## Client side configuration
Download the Restfulie's jars and add to your classpath.

## Resource
As restulie uses XStream to marshall and unmarshall objects, we need to annotate informing an alias that will be matched on the xml.
<pre>
  @XStreamAlias("item")
  public class Item {
     private Integer id;
     private String name;
     private Double price;

    //getters and setters
  }
</pre>

#Hypermedia navigation
Here we are, ready to hypermdia navigation.
<pre>
  RestClient restfulie = Restfulie.custom();
  restfulie.getMediaTypes().register(new XmlMediaType().withTypes(Item.class));
  Response response = Restfulie.at("http://localhost:8080/myapp/items").accept("application/xml").get();
  //printing the xml returned
  System.out.println(response.getBody()); 
  //retrieving our resource
  Item item = response.getResource(); 
  //following the hypermedia link, the resource() method is statically imported from 
  resource(item).getLink("self").follow().get();  
</pre>