To see how many instances are running

    heroku ps
dejavu right? we saw this earlier, but with 
    
    web=1
attached at the end...The difference now is that this simply prints instances...

Quote from the Getting Started Guide on Scalability and Time Limits
>By default, your app is deployed on a free dyno. Free dynos will sleep after a half hour of inactivity and they can be active (receiving traffic) for no more than 18 hours a day before going to sleep. If a free dyno is sleeping, and it hasn’t exceeded the 18 hours, any web request will wake it. This causes a delay of a few seconds for the first request upon waking. Subsequent requests will perform normally.

>To avoid dyno sleeping, you can upgrade to a hobby or professional dyno type as described in the Dyno Types article. For example, if you migrate your app to a professional dyno, you can easily scale it by running a command telling Heroku to execute a specific number of dynos, each running your web process type.

>### TLDR: 30min inactivity -> sleep; 18hr/day max active cap -> sleep