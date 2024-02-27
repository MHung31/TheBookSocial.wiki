## Redux State Outline

```
books: {
    all_books: {
        id: {
            author: string
            id: integer
            length: integer
            num_comments: integer
            preview: string
            title: string
        }
    }
    book_details:{
        author: string
        id: integer
        content: text
        preview: string
        title: string
    }
    favorite_books:{
        id: {
            author: string
            id: integer
            length: integer
            num_comments: integer
            preview: string
            title: string
        }
    }
}

clubs: {
    club_books: {
        id: {
            author: string
            id: integer
            length: integer
            num_comments: integer
            preview: string
            title: string
        }
    }
    club_members: {
        id: {
            avatar: string
            email: string
            first_name: string
            id: integer
            last_name: string
            username: string
        }
    }
    clubs: {
        id: {
            is: integer
            is_public: boolean
            title: string
            user_id: integer
        }
    }

}

comments: {
    id: {
        book_id: integer
        book_location: string
        comment: string
        created_at: date
        flagged: boolean
        id: string
        user: {
            avatar: string
            email: string
            first_name: string
            id: integer
            last_name: string
            username: string
        }
        visibility: string
    }
}

profile: {
    followers: {
        id: {
            avatar: string
            email: string
            first_name: string
            id: integer
            last_name: string
            username: string
        }
    }
    following: {
        id: {
            avatar: string
            email: string
            first_name: string
            id: integer
            last_name: string
            username: string
        }
    }
    reactions: {
        id: {
            comment_id: integer
            created_at: date
            flagger: boolean
            id: integer
            reaction: string
            user_id: integer
        }
    }
    user: {
        avatar: string
        email: string
        first_name: string
        id: integer
        last_name: string
        username: string
    }

}

reactions: {
    id: {
        comment_id: integer
        created_at: date
        flagger: boolean
        id: integer
        reaction: string
        user_id: integer
    }
}

session: {
    all_users: {
        id: {
            avatar: string
            email: string
            first_name: string
            id: integer
            last_name: string
            username: string
        }
    }
    following: {
        id: {
            avatar: string
            email: string
            first_name: string
            id: integer
            last_name: string
            username: string
        }
    }
    user: {
        avatar: string
        email: string
        first_name: string
        id: integer
        last_name: string
        username: string
    }
}

```
