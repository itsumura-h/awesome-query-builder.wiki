template

---

## Language
### [Library](http://official-url-or-githb-page)

```
// SELECT * FROM users WHERE name = John LIMIT 1;

// SELECT * FROM users WHERE id = 3 LIMIT 1;

// SELECT name, email as user_email FROM users;

// SELECT * FROM users WHERE votes = 100 AND age > 35;

// SELECT users.*, contacts.phone, orders.price
// JOIN contacts ON users.id = contacts.user_id
// JOIN orders ON users.id = orders.user_id
// WHERE users;

// INSERT INTO users (email, votes) VALUES (kayla@example.com, 0);

// UPDATE users SET votes = 1 WHERE id = 1; 

// DELETE FROM users WHERE votes > 100;

```