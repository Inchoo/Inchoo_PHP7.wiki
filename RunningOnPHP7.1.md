Two facts:

1. This extension enables you to run Magento 1 on PHP 7.1. It's tested, and we are even making some subtle fixes so it doesn't fill the logs with warnings so much.
2. It's pointless.

**Wait, wha?!?**

I said what I meant to say. Don't run M 1 on PHP 7.1. Let's backtrack a bit - why is it good to upgrade from PHP 5.6 to 7.0? Because performance is much better. You have no use of new features in PHP 7, because neither the M core nor extensions use any. (And never will.) [Speaking of that, not even M 2 uses any of the PHP 7 features.]

If you upgrade from PHP 7.0 to 7.1, you still don't get to use it's new features, and the performance is same. The only thing you get are more deprecation warnings in logs.

So, why did we took the trouble to make this extension enable smoother running on PHP 7.1? Because people asked for it, and we were curious. But, seriously, don't. Stick to PHP 7.0.*, it simply runs M 1 better.

**TL;DR;**

5.6 -> 7.0 yeah!

7.0 -> 7.1 don't bother