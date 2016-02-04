I didn't do much with the chat. That sort of thing isn't my area so I grabbed whatever information I could for it.

What you need to know:
 * They use PubNub.com as their back end chat service. It's a leading webRTC service with tons of features and capabilities not implemented by Anomo. Notably, it supports voice and video chat.
 * As far as I can tell, the Subscription key is sub-c-f774d022-0e88-11e5-9913-02ee2ddab7fe
 * As far as I can tell, the Publish key is pub-c-566a480c-5171-4e10-9a2a-aad6af4a59c8

With that information you should be able to build something, maybe? I don't know. One of the API End points I didn't add to the endpoint page is the following, mostly because I didn't exactly know it's purpose or implication. I only had it show up in my testing a few times but i didn't really test the chat all that much.

https://ws.anomo.com/v210/index.php/webservice/chat/send_ios_chat_push/**Token**/**UserID**

I think there's some post data to be sent but i can't remember.