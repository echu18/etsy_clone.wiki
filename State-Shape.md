```JavaScript 
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "crafty123",
                email: "crafty123mail@yahoo.com",
                store_name: "WheatStudios",
                authored_reviews: [1, 3],
                },
            2: {
                id: 2,
                username: "scrapbook_lemons",
                email: "lemontree@gmail.com",
                store_name: "ScrapbookLemons",
                authored_reviews: [2, 5],
                },
            3: {
                id: 3,
                username: "red_rover",
                email: "fuzzynotebook@gmail.com",
                store_name: "TXDesigns",
                authored_reviews: [4],
                }
            },
        products: {
            53: {
                id: 53,
                name: "Calligraphy Kit",
                description: "Practice and making mistakes is the best way to develop your own signature style...",
                price: 30.00,
                store_id: 17,
                categories: [22]      
                },
            54: {
                id: 54,
                name: "Personalized Leather Notebook",
                description: "You can get your leather journal with OR without engraved initials, name, or date!",
                price: 35.00,
                store_id: 18,
                categories: [23, 52, 19]    
                },
            55: {
                id: 55,
                name: "Hand Forged Initials Necklace",
                description: "This necklace would make the perfect gift for yourself or someone else.",
                price: 61.00,
                store_id: 19,
                categories: [24, 12]      
                },
            },
        cart_items: {
            92: {
                id: 92,
                user_id: 1,
                product_id: 54,
                quantity: 1
                },
            93: {
                id: 93,
                user_id: 2,
                product_id: 55,
                quantity: 3,
                },
            94: {
                id: 94,
                user_id: 3,
                product_id: 53,
                quantity: 2
                },
            },
        reviews: {
                11: {
                    id: 11,
                    body: "Very happy with my purchase!",
                    author_id: 11,
                    product_id: 53,
                    rating: 5
                    },
                23: {
                    id: 23,
                    body: "Super cute! Seller was very patient & kind with me, very fast shipping!",
                    author_id: 1, 
                    product_id: 54,
                    rating: 5
                },
                82: {
                    id: 82,
                    body: "Wow! I put this on the wall in my home office. I love it!!",
                    author_id: 1,
                    product_id: 55,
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
