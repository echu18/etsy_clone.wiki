```JavaScript 
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "crafty123",
                email: "crafty123mail@yahoo.com",
                storeName: "WheatStudios",
                authoredReviews: [1, 3],
                },
            2: {
                id: 2,
                username: "scrapbooklemons",
                email: "lemontree@gmail.com",
                storeName: "ScrapbookLemons",
                authoredReviews: [2, 5],
                },
            3: {
                id: 3,
                username: "red_rover",
                email: "fuzzynotebook@gmail.com",
                storeName: "TXDesigns",
                authoredReviews: [4],
                }
            },
        products: {
            53: {
                id: 53,
                name: "Calligraphy Kit",
                description: "Practice and making mistakes is the best way to develop your own signature style...",
                price: 30.00,
                storeId: 17,
                categories: [22]      
                },
            54: {
                id: 54,
                name: "Personalized Leather Notebook",
                description: "You can get your leather journal with OR without engraved initials, name, or date!",
                price: 35.00,
                storeId: 18,
                categories: [23, 52, 19]    
                },
            55: {
                id: 55,
                name: "Hand Forged Initials Necklace",
                description: "This necklace would make the perfect gift for yourself or someone else.",
                price: 61.00,
                storeId: 19,
                categories: [24, 12]      
                },
            },
        cart_items: {
            92: {
                id: 92,
                userId: 1,
                productId: 54,
                quantity: 1
                },
            93: {
                id: 93,
                userId: 2,
                productId: 55,
                quantity: 3,
                },
            94: {
                id: 94,
                userId: 3,
                productId: 53,
                quantity: 2
                },
            },
        reviews: {
                11: {
                    id: 11,
                    body: "Very happy with my purchase!",
                    authorId: 11,
                    productId: 53,
                    rating: 5
                    },
                23: {
                    id: 23,
                    body: "Super cute! Seller was very patient & kind with me, very fast shipping!",
                    authorId: 1, 
                    productId: 54,
                    rating: 5
                },
                82: {
                    id: 82,
                    body: "Wow! I put this on the wall in my home office. I love it!!",
                    authorId: 1,
                    productId: 55,
                    rating: 4
                },
            },
        ui: {
            loading: true / false
            },
        errors: {
            login: ["Incorrect username/password combination"],
            checkout: ["Please log in to check out"]
            },
        session: { currentUserId: 12 }
    }
}
