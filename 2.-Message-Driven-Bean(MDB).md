  
    Message Driven Bean (MDB) is a asynchronous message consumer. 
    While MDBs do the job of receiving and processing the incoming messages, 
    EJB container, in which the MDB runs, takes care of providing the services 
       such as transactions, security, resource, concurrency, message acknowledgement.

    An MDB is any java class that is annotated with @MessageDriven or declared as MDB in deployment descriptor. 
    If both annotation and deployment descriptor are used, the properties of annotation 
       will be overwritten by deployment descriptor.

    MDBs are anonymous and have no client visibility identity. They dont have any business interfaces. 
       MDBs must 
	  1. implement MessageListener.
	  2. be public
	  3. not abstract or final
	  4. contain no arg public constructor
	  5. must not define finalize method
		
		
    If an MDB implements multiple interfaces, the message listener interface must be specified 
    as the parameter of the annotation @MessageDriven.

    Lifecycle callback methods:
       @PostConstruct
       @PreDestroy

    @MessageDriven annotation takes the activationConfig property 
      and  activationConfig accepts below parameters
        @ActivationConfigProperty	--  A set of properties used to specify the destination name, type, 
                                                                                  acknowledgement type etc
        mappedName			--  Physical JNDI name of the destination(topic/queue) 
                                                                     to which MDB is listening

    MDB contains a single method with below syntax
	   public void onMessage(Message message) {}

	
    EJB Container provides two message acknowledgement modes: 
        Auto-Acknowlege - Acknowlegement happens after the completion of onMessage method. 
                           This ensures no duplicate message delivery.
        Dups-ok-acknowledge - Acknowlegement happens lazily, 
                              means there could be duplicate delivery of message. 

    The activationConfig can take the below properties:
	1. Message acknowledgement
	2. Message selector
	3. Message destination
	4. Subscription durability

    Below is the example of a MDB with various activationConfig properties
	
	@MessageDriven(activationConfig= 
		{@ActivationConfigProperty(propertyName="destinationName",propertyValue="StatusMessageTopic"),
			@ActivationConfigProperty(propertyName="destinationType",propertyValue="javax.jms.Topic"),
			@ActivationConfigProperty(propertyName="subscriptionDurability", propertyValue="Durable"),
			@ActivationConfigProperty(propertyName="acknowledgeMode", propertyValue="Dups-ok-acknowledge")}, 
				mappedName="StatusMessageTopic")
	public class StatusMailerBean implements javax.jms.MessageListener{
	}
	

    If the MDB is intended to listen to a topic, the bean provider may further indicate 
      the durability of the subscription.
	 Durable: Durable topic subscription ensures that the messages are not missed 
                   even if the EJB server is not running. 
			 
	Non-Durable: Messages will be delivered only when the EJB server is running and MDB is listening the messages. 
        
        Note that queues by default provide the durability of the messages.	
	
     refer page#140 of the ejb specification for the life cycle diagram of MDB.
	
	
	