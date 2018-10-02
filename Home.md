Hi. This Github page is used to share my Instagram dataset work.<br>
Instagram Comments dataset in MySQL query format, containing 2,360,584 comments from random media in Instagram, collected in August 2018.<br>
<br>
Feel free to use it for any kind of research, e.g. sentiment analysis or other NLP task, BUT strictly please cite my work : <br>
<b>K. R. Purba, D. Asirvatham and R. K. Murugesan, "A Study on the Methods to Identify and Classify Cyberbullying in Social Media," in 4th International Conference on Advances in Computing, Communication & Automation (ICACCA 2018), Selangor, 2018.</b>
<br><br>
Paper title : A Study on the Methods to Identify and Classify Cyberbullying in Social Media<br>
Authors : Kristo Radion Purba, David Asirvatham, Raja Kumar Murugesan<br>
Conference : 4th International Conference on Advances in Computing, Communication & Automation (ICACCA 2018)<br>
<br>
Table structure :<br>
CREATE TABLE `media_comments` (<br>
`id` bigint(20) NOT NULL,<br>
`media_id` bigint(20) NOT NULL,<br>
`media_shortcode` varchar(155) COLLATE utf8mb4_bin DEFAULT NULL,<br>
`commenter_id` bigint(20) NOT NULL,<br>
`comment` mediumtext COLLATE utf8mb4_bin NOT NULL,<br>
`created_at` int(11) NOT NULL,<br>
PRIMARY KEY (`id`)<br>
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;<br>
<br>
Description :<br>
id = Comment ID from instagram<br>
media_id = Media ID from instagram<br>
media_shortcode = The media shortcode from instagram, you can open the media using https://www.instagram.com/p/SHORTCODE<br>
commenter_id = User ID, you can open the user page using https://insee.me/u/USER_ID<br>
comment = Comment content<br>
created_at = UNIX timestamp<br>
<br>
Download the dataset from : <a href="https://1drv.ms/u/s!AnG__8HZE2yo4Ghue-dB9FKiCfPp" target=_blank>https://1drv.ms/u/s!AnG__8HZE2yo4Ghue-dB9FKiCfPp</a><br>
This database is using utf8mb4_bin to preserve the emoticons, to import :<br>
<b>mysql -u USERNAME -p PASSWORD --default-character-set=utf8mb4 USER_DATABASE < media_comments.sql</b><br>
Reach me at kristoradion@live.com