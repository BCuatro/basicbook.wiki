{   
> entities:{
  
> > users:{    

> > > 1:{    

> > > > id, 
> > > > username,  
> > > > photo,    
> > > > first_name,   
> > > > last_name,   
> > > > bio,    
> > > > birth_date,    
> > > > friends, 
  
> > > }   

> > },    
     
> > posts:{   
> > > 1:{   
> > > > id,    
> > > > body,    
> > > > authorId,    
> > > > wallId, 
   
> > > } 
  
> > }

> > comments:{

> > > 1:{
> > > > id,
> > > > body,
> > > > authorId
> > > > postId

> > > }
> > }

> > likes: {

> > > 1:{

> > > > id
> > > > userId
> > > > postId
> > > }

> > }

> > errors:{
> > > sessionForm: [error]    
> > > postForm: [error] 
   
> > }

> > session {current_user}

}


        