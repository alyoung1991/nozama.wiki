```
{
    users: {
            1: {
              id: 1,
              email: 'albertoyoungdev@gmail.com'
            }
            2: {
                id: 2,
                email: 'johndoe@gmail.com'
            },
            3: {
                id: 3,
                email: 'jamesbond007@gmail.com'
            }
        },
    products: {
            1: {
                id: 1,
                name: 'xbox one',
                description: '256gb series s model'
            }
            2: {
                id: 2,
                title: 'hydro flask',
                description: '16 oz skinny bottle'
            }
            3: {
                id: 3,
                title: 'blue bell adult dog food',
                description: '40lb bag'
            }
        },
        reviews: {
            1: {
                id: 1,
                userId: 1,
                productId: 2,
                headline: 'best water bottle on the market',
                body: 'Keeps my water cold for days',
                rating: 5,
                dateCreated: October 1, 2021
            },
            2: {
                id: 2,
                userId: 1,
                productId: 3,
                headline: 'Made my dog sick',
                body: 'Will never buy this product again',
                rating: 1,
                dateCreated: October 21, 2021
            }
        },
        cartItems: { 
           1: { 
               id: 1,
               productId: 1,
               userId: 1,
               quantity: 1
           },
           2: { 
               id: 2,
               productId: 1,
               userId: 2,
               quantity: 1
           }
      }
}
```