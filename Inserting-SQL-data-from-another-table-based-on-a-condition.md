```DECLARE @predmetTypeId INT
SET @predmetTypeId = 12

Insert into AspNetUserUloga (AspNetUserId, UlogaId, PredmetTypeId, NaruciteljId)
select u.id, 3, @predmetTypeId, 1
from AspNetUsers u
join Predlagatelj p on u.Id = p.AspNetUserId
where u.Id not in (select distinct AspNetUserId from AspNetUserUloga where predmetTypeId = @predmetTypeId)
and p.PredlagateljTypeId = 2```