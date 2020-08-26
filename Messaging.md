## Messages

Messages (or events) are passed between entities. Messages can either be dispatched on the frame they are created, or queued to be dispatched a certain number of frames later. The message queue is 40 elements large. When a message is dispatched, it is processed by the target entity's `handle_message` function.