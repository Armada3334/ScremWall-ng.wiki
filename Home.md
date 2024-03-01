# Welcome!

# What IS a NGFW?
[Wikipedia describes a NGFW](https://en.m.wikipedia.org/wiki/Next-generation_firewall#targetText=A%20next%2Dgeneration%20firewall%20(NGFW,intrusion%20prevention%20system%20(IPS).) as combining a conventional [firewall](https://en.m.wikipedia.org/wiki/Firewall_(computing)) with other network device filtering functions, such as an [application firewall](https://en.m.wikipedia.org/wiki/Application_firewall) using in-line [deep packet inspection](https://en.m.wikipedia.org/wiki/Deep_packet_inspection) (DPI), an [intrusion prevention system](https://en.m.wikipedia.org/wiki/Intrusion_prevention_system) (IPS).

We have DPI within linux, sure. We have an open source repository of apps through [nDPI](https://www.ntop.org/products/deep-packet-inspection/ndpi/) and otherwise... we also have IPS tools like Suricata that are open source. So why aren't there any open source NGFW's?

Sure, you can get a 'free' TLS inspecting 'NFGW' through ZenArmour, but nothing truly open-code, fully free to use.

This lies in the "in line" part of DPI. Deep packet inspection is slow, databases need to be comprehensive, and boy oh boy is it a HELL of a lot of work to get everything working together. So, what do we need to do to get something open source available for the community that isn't just some barely functioning project on some random computer out there somewhere? We start somewhere. 

# What's the intention?
I intend at trying my hand in using as many open source technologies and custom code to beat the open source community into finally having SOMETHING good enough to compete with the likes of pfSense and opnSense as a genuine offering in the modern world of advanced 

# Is this gonna get done?
Idk, this is a huge project and I'm a terrible programmer. But I at least want to try. My hope is that if I get a proof of concept working, others with way more coding expertise will swoop in with wings of gold and carry my poor network engineering background into a working project that's viable to be used by everyone.

So, here's to hoping.