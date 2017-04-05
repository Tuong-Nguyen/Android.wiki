# What is HaMeR?
The HaMeR framework allows background threads to send `messages` or post `runnables` to UI thread and any other thread's `MessageQueue` via handlers.

HaMeR refers to `Handler`, `Message` and `Runnable`

[HaMeR framework](https://raw.githubusercontent.com/wiki/Tuong-Nguyen/Android/images/HaMeR.JPG)

**Notes:**
> * UI thread has a `looper` by default.
> * If the thread does not have a `looper`, this handler won't be able to receive messages so an exception is thrown.