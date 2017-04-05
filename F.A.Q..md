#### I started the app and all I see is a white page.
Check the console and / or networks tab for your browser.  If you see 401s then that means the setup for the application failed.  Try the following to see if it resolves the issue:
1. Make sure you've run `yarn run setup`
1. Make sure you have generated an access token with the correct permissions
1. Make sure you've set your username and access token correctly in _src/services/credentials.ts_.

#### I see personal repos in the the following repos view.  Is that expected?
Yes!  You can watch / subscribe to your own repos, and thus they will show in the _following_ list.

#### Being the savvy user that I am, I looked at the code and see that you are using Redux.  Naturally I have to ask, but _why_?
Great question savvy user!  Given your eagle eye for front-end development technologies, this is a good topic of discussion.  My understanding is that Redux is especially useful when state needs to be shared across multiple components within the application.  As you are implying, yes, I could have just made the AJAX calls in each of my view components and just used `setState`.  However, there are a couple reasons why I didn't
1.  Mounting / Unmounting components will nuke any state persistence.  Centralizing state management outside of any one component won't reset the view component's state each time.  So for example, loading 90 subscribed repos, then navigating to personal repos, and back again, you will still see those 90 repos.
1. Well shoot, if reason 1 wasn't enough, then hopefully this will work for ya!  I plan on adding features for a notifications stream, maybe real time updates, etc and having state centralized is a must.  I'm future proofing, I'm future proofing!
1. You're still here?  Yeesh.  Ok well, here's the most honest of honest truths.  This project is mostly a learning exercise in React, and well, I'm a sucker for hype, so I decided to Redux allthethings.  So yes, I'm mostly using it to get first hand experience so as to better understand its strengths and weakeness as a state management paradigm.  So there!!  
1. Ok, I'm really out of reasons now.  Can we just 🤝 and call it day?  Thanks, you're the best!

#### I see personal repos in the the following repos view.  Is that expected?
Yes!  You can watch / subscribe to your own repos, and thus they will show in the _following_ list.