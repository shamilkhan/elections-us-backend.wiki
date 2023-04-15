Welcome to the elections-us-backend wiki!

```sql
INSERT INTO states (name, electoral_votes) VALUES 
('California', 55);
INSERT INTO counties (name, state_id) VALUES 
('Alameda', 1),
('Contra Costa', 1),
('Fresno', 1),
('Los Angeles', 1),
('Marin', 1),
('Monterey', 1),
('Orange', 1),
('Riverside', 1),
('Sacramento', 1),
('San Bernardino', 1),
('San Diego', 1),
('San Francisco', 1),
('San Joaquin', 1),
('San Luis Obispo', 1),
('San Mateo', 1),
('Santa Barbara', 1),
('Santa Clara', 1),
('Santa Cruz', 1),
('Solano', 1),
('Sonoma', 1),
('Stanislaus', 1),
('Ventura', 1);
INSERT INTO cities (name, state_id, county_id) VALUES 
('Los Angeles', 1, 4),
('San Diego', 1, 10),
('San Jose', 1, 17);
INSERT INTO parties (name) VALUES 
('Democratic'),
('Republican');
INSERT INTO candidates (name, party_id) VALUES 
('Joe Biden', 1),
('Donald Trump', 2);
INSERT INTO elections (name, year, type, start_date, end_date) VALUES 
('2020 Presidential Election', 2020, 'General', '2020-11-03', '2020-11-03');
INSERT INTO state_election_results (election_id, state_id, winner_id, total_votes, candidate_votes) VALUES 
(1, 1, 1, 1111111, '{"1": 555555, "2": 555556}');
INSERT INTO county_election_results (election_id, county_id, winner_id, total_votes, candidate_votes) VALUES 
(1, 4, 1, 444444, '{"1": 222222, "2": 222222}'),
(1, 10, 1, 333333, '{"1": 166666, "2": 166667}');
INSERT INTO city_election_results (election_id, city_id, winner_id, total_votes, candidate_votes) VALUES 
(1, 1, 1, 222222, '{"1": 111111, "2": 111111}'),
(1, 2, 1, 111111, '{"1": 55555, "2": 55556}'),
(1, 3, 1, 333333, '{"1": 166666, "2": 166667}');
```