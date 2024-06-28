

`/* `
`//`
`// Community Forums`
`// Copyright (c) 2013-2024`
`// by DNN Community`
`//`
`// Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated `
`// documentation files (the "Software"), to deal in the Software without restriction, including without limitation `
`// the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and `
`// to permit persons to whom the Software is furnished to do so, subject to the following conditions:`
`//`
`// The above copyright notice and this permission notice shall be included in all copies or substantial portions `
`// of the Software.`
`//`
`// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED `
`// TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL `
`// THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF `
`// CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER `
`// DEALINGS IN THE SOFTWARE.`
`//`
`*/`

`/*`

`//	This script can be used to detect forums and forum groups with missing permissions.`
`//	You will need to adjust this script if you use a schema other than [dbo], and/or if you use an object_qualifier. `

`*/`

`/* Run these two commands to see if you have orphaned permissions */`
`PRINT 'Forums with missing Permissions';`
`PRINT '-------------------------------';`
`SELECT f.ForumId, f.ForumName, f.PermissionsId `
`FROM  [dbo].[activeforums_Forums] f`
`LEFT OUTER JOIN  [dbo].[activeforums_Permissions] p`
`ON p.PermissionsId = f.PermissionsId `
`WHERE p.PermissionsId IS NULL;`

`PRINT 'Forum Groups with missing Permissions';`
`PRINT '-------------------------------------';`
`SELECT g.ForumGroupId, g.GroupName, g.PermissionsId `
`FROM  [dbo].[activeforums_Groups] g`
`LEFT OUTER JOIN  [dbo].[activeforums_Permissions] p`
`ON p.PermissionsId = g.PermissionsId `
`WHERE p.PermissionsId IS NULL;`


`/* This creates a record to use for the missing permissions; it will have NO permissions */`

`/* Only remove the comment below and the line at the end of this script when you are comfortable with what is being performed. `
   `If you are in doubt, please post an issue on https://github.com/DNNCommunity/Dnn.CommunityForums for more guidance`
`*/`


`/*`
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
           `'||||')`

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

`*/`


