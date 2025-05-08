If you get a popup message like this:
![image](https://github.com/user-attachments/assets/51f5bc9f-892a-411c-9bb1-43ebbbe8c269)

Check using your browser tools, and if you're getting a 405 (Method not allowed)
![image](https://github.com/user-attachments/assets/ccc73139-a7f5-4dff-8d3a-911d8418cc32)

You likely need to remove the "WebDAV" module from IIS.
This prevents PUT and DELETE APIs.
![image](https://github.com/user-attachments/assets/41f99af3-3691-4062-ab82-4eb58fdea5d6)

See also these for further discussion

https://github.com/DNNCommunity/Dnn.CommunityForums/issues/1277

https://github.com/dnnsoftware/Dnn.Platform/issues/6027

https://github.com/2sic/2sxc/issues/2205