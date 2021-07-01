```
DECLARE @subjectTypeId INT
SET @subjectTypeId = 12

Insert into AspNetUserRole (AspNetUserId, RoleId, SubjectTypeId, OrderId)
select u.id, 3, @subjectTypeId , 1
from AspNetUsers u
join Person p on u.Id = p.AspNetUserId
where u.Id not in (select distinct AspNetUserId from AspNetUserUloga where subjectTypeId = @subjectTypeId)
and p.PersonTypeId = 2