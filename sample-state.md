```{
  entities: {
    products: {
      1: {
        id: 1,
        name: "unAbleton Live",
        category: "live_standard", 
        cost: 449, 
        details: "main music making software...",
        license: "23jsdhasdfa;lksjdfageu", 
        audioUrl: "{audio file url}", 
        pictureUrl: "{picture file url}", 
        
      },
      2: {
        id: 2,
        name: "unAbleton Pull",
        category: "hardware", 
        cost: 799, 
        details: "main music making hardware...",
        license: "23jsdhasdfa;lksjdfageu", 
        audioUrl: "{audio file url}", 
        pictureUrl: "{picture file url}", 
      },
      3: {
        name: "Example soundPack",
        category: "soundpack", 
        cost: 19, 
        details: "music pack with drum sounds",
        license: "23jsdhasdfa;lksjdfageu", 
        audioUrl: "{audio file url}", 
        pictureUrl: "{picture file url}", 
      }
    },
    users: {
      1: {
        id: 1,
        username: "alex_k",  
             
      },
    },
    orders: {
        1: {
           id: 1, 
           userId: 1,
           productId: 2
        }
    }
  },
  
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}```