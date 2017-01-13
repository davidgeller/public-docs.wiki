It’s been a few weeks now since I jumped into the Ionic2 and Firebase pool. For a while I was neck-deep trying to figure things out. Ionic2, being relatively new and still in beta, presented vast challenges due to brittle code and sparse documentation. Firebase, while quite mature, was still challenging because it was new to me and some of its linkages to Ionic2 / Angular2 were also new.

###Testing###

Testing during development is critically important. While module and code-specific tests are important, I also just wanted a simple way to start up Ionic and always view my project in Chrome (I normally use Safari as my desktop browser). This shell script made it easy:

    #!/bin/sh
    ionic serve —  browser “Google Chrome”