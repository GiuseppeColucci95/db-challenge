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

SELECT users.id, users.username, COUNT(medias.user_id) as numero_media 
FROM users
JOIN medias ON users.id = medias.user_id
GROUP BY users.id
ORDER BY numero_media DESC

5. Ordina gli utenti per totale di likes ricevuti nei loro posts (25)

SELECT users.id, users.username, COUNT(likes.user_id) as numero_likes
FROM users
JOIN likes ON users.id = likes.user_id
GROUP BY users.id
ORDER BY numero_likes DESC

6. Seleziona tutti i post degli utenti tra i 20 e i 30 anni (49)

SELECT *
FROM posts
JOIN users ON users.id = posts.user_id
WHERE TIMESTAMPDIFF(YEAR, users.birthdate, posts.date) BETWEEN 20 AND 30

7. Seleziona il numero di post e di media per ogni utente (25)

SELECT users.id, users.username, COUNT(DISTINCT posts.id) AS numero_post, COUNT(DISTINCT medias.id) AS numero_media
FROM users
LEFT JOIN posts ON users.id = posts.user_id
LEFT JOIN medias ON users.id = medias.user_id
GROUP BY users.id
ORDER BY users.id