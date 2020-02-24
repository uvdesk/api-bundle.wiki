### **For creating a new ticket:**
________________________________________________________________

  API URL:  {helpdesk_url}/api/v1/ticket

  Method:  POST

  Authorization: Basic {API token}

  message :       (your message)   
 
  actAsType :     (agent/customer)

  actAsEmail:    (if actASType is agent then spacify  actAsEmail as agent Email if actAsType is customer then 
  don't need for this parameter)

  name:          (customer name)       
      
  subject:       (Ticket subject) 
                   
  from:          (Customer Email) 

**Optional Inputs:**
                                       
  attachments
________________________________________________________________



### **For Adding a Reply or thread:**
________________________________________________________________

  API URL:  {helpdesk_url}/api/v1/ticket/{ticketid}/thread

  Method:  POST

  Authorization: Basic {API token}

  message:         (your reply)   
                   
  actAsType:      (agent/customer)  
                
  actAsEmail:      (email Id)       
                 
  threadType:     (reply/forword/note)

**Optional Inputs:**
                                       
  attachments
___________________________________________________________________



### **For Adding a Reply or thread:**
____________________________________________________________________

  API URL: {helpdesk_url}/api/v1/tickets     
                 
  Method: GET        
                               
  Authorization:  Basic {API token}                
                                                   
**Optional Inputs:**
                                                                         
  actAsType:    (agent/customer)       
            
  actAsEmail:   (email Id)   

______________________________________________________________________



### **Moving a ticket into trash:**
_______________________________________________________________________

   API URL: {helpdesk_url}/api/v1/trash/ticket/{ticketId}  
     
   Method: PUT        
                                
   Authorization:  Basic {API token} 
_______________________________________________________________________



**Loading a ticket or view ticket:**
_______________________________________________________________________

   API URL: {helpdesk_url}/api/v1/ticket/{ticketId}   
     
   Method: GET        
                                
   Authorization: Basic {API token} 

________________________________________________________________________


