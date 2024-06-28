If you have a very old version of DNN Community Forums (perhaps from when it was called Active Forums), you might run into some database integrity issues. You likely will never run into these issues if you started with DNN Community Forums with version 7.7 or later, because we dramatically improved database referential integrity. But if you started with an older version, you possibly could have some orphaned data. In particular, I ran into it from Forums that were created back in 2008--but didn't even notice until testing the new 8.1 release candidate. Why it's just started to become an issue is because the Forums module used to retrieve most data using SQL stored procedures, and you can use COALESCE, etc. to handle missing related data. But as we move DNN Community Forums to use the DNN DAL2 APIs, null reference exceptions can occur when database integrity is an issue. So far, I've found two cases where it happened:
1. Missing Forum Group for Forum
2. Missing Permissions for Forum or Forum Group

We've added a little bit of protection into the DNN Community Forums so that -- if you ever do encounter this, rather than an ugly crash, you will get some alerts posted to the DNN Admin Log:
![image](https://github.com/DNNCommunity/Dnn.CommunityForums/assets/9553126/4f20d250-045e-41dd-bb80-fd856e4cf078)

You can use the script below to detect and repair issues with missing permissions.



/* 

//
// Community Forums
// Copyright (c) 2013-2024
// by DNN Community
//
// Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated 
// documentation files (the "Software"), to deal in the Software without restriction, including without limitation 
// the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and 
// to permit persons to whom the Software is furnished to do so, subject to the following conditions:
//
// The above copyright notice and this permission notice shall be included in all copies or substantial portions 
// of the Software.
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED 
// TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL 
// THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF 
// CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER 
// DEALINGS IN THE SOFTWARE.
//

*/

/*

// This script can be used to detect forums and forum groups with missing permissions.
// If you uncomment the bottom portion, it will create a new permissions record, and set that for the orphaned values.
// You will need to adjust this script if you use a schema other than [dbo], and/or if you use an object_qualifier. 

*/

/* Run these two commands to see if you have orphaned permissions */

`SELECT f.ForumId, f.ForumName, f.PermissionsId `
`FROM [dbo].[activeforums_Forums] f`
`LEFT OUTER JOIN  [dbo].[activeforums_Permissions] p`
`ON p.PermissionsId = f.PermissionsId `
`WHERE p.PermissionsId IS NULL;`


`SELECT g.ForumGroupId, g.GroupName, g.PermissionsId `
`FROM [dbo].[activeforums_Groups] g`
`LEFT OUTER JOIN  [dbo].[activeforums_Permissions] p`
`ON p.PermissionsId = g.PermissionsId `
`WHERE p.PermissionsId IS NULL;`


/* 
Only remove the comment below and the line at the end of this script when you are comfortable with what is being performed. 
If you are in doubt, please post an issue on https://github.com/DNNCommunity/Dnn.CommunityForums for more guidance
*/


/*

`INSERT INTO [dbo].[activeforums_Permissions]`
           `([CanView]`
           `,[CanRead]`
           `,[CanCreate]`
           `,[CanReply]`
           `,[CanEdit]`
           `,[CanDelete]`
           `,[CanLock]`
           `,[CanPin]`
           `,[CanAttach]`
           `,[CanPoll]`
           `,[CanBlock]`
           `,[CanTrust]`
           `,[CanSubscribe]`
           `,[CanAnnounce]`
           `,[CanModApprove]`
           `,[CanModMove]`
           `,[CanModSplit]`
           `,[CanModDelete]`
           `,[CanModUser]`
           `,[CanModEdit]`
           `,[CanModLock]`
           `,[CanModPin]`
           `,[CanTag]`
           `,[CanCategorize]`
           `,[CanPrioritize])`
     `VALUES`
           `('||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||',`
           `'||||');`

`DECLARE @PermissionId int = SCOPE_IDENTITY();`

`UPDATE f `
`SET PermissionsId = @PermissionId`
`FROM [dbo].[activeforums_Forums] f`
`LEFT OUTER JOIN  [dbo].[activeforums_Permissions] p`
`ON p.PermissionsId = f.PermissionsId `
`WHERE p.PermissionsId IS NULL;`

`UPDATE g`
`SET PermissionsId = @PermissionId`
`FROM  [dbo].[activeforums_Groups] g`
`LEFT OUTER JOIN  [dbo].[activeforums_Permissions] p`
`ON p.PermissionsId = g.PermissionsId `
`WHERE p.PermissionsId IS NULL;`

*/


