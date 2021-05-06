## Database

Note: Make sure your syntax is correct. [Validator Example](https://www.eversql.com/sql-syntax-check-validator/) 

### Establishing a OneToMany-ManyToOne bidirectional using @JoinTable
From what I could find and just trial and error the @JoinTable needs to be in both files. 

`@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.LAZY, orphanRemoval = true)
    @JoinTable(name = "users_booklists", joinColumns = @JoinColumn(name = "booklists_id"), inverseJoinColumns = @JoinColumn(name = "user_id"))
    private Set<BookList> booklists = new HashSet<BookList>();`


`@ManyToOne()
    @JoinTable(name = "users_booklists", joinColumns = @JoinColumn(name = "booklists_id"), inverseJoinColumns = @JoinColumn(name = "user_id"))
    private User user`