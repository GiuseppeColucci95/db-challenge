1. Seleziona tutti gli utenti e calcolane l'età (25)

SELECT id, username, TIMESTAMPDIFF(YEAR, birthdate, CURDATE()) as age 
FROM social_db.users

2. Seleziona tutti i post senza Like (13)

SELECT posts.*
FROM posts
LEFT JOIN likes ON posts.id = likes.post_id
WHERE likes.post_id IS NULL

3. Conta il numero di like per ogni post (165)

SELECT posts.id, posts.title, COUNT(likes.post_id) as number_of_like
FROM posts
LEFT JOIN likes ON posts.id = likes.post_id
GROUP BY posts.id

4. Ordina gli utenti per il numero di media caricati (25)

