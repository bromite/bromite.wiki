Bromite does not address fingerprinting in any particular way (e.g. spoofing), but rather aims at reducing leaked information.

Current features of Bromite which have impact (negative/positive) on browser fingerprinting:
* no battery API information is returned
* User-Agent does not contain phone model and build identifier
* some Canvas and AudioContext functions are disabled

# Further reads

* https://wiki.mozilla.org/Fingerprinting
* https://www.chromium.org/Home/chromium-security/client-identification-mechanisms
* More links here: https://amiunique.org/links
* https://hal.inria.fr/hal-01527580/file/fprandom-essos17.pdf
* http://www.www2015.it/documents/proceedings/proceedings/p820.pdf
* http://www.gsd.inesc-id.pt/~mpc/pubs/fingerprinting-trustcom2016.pdf
* [Tracking Mobile Web Users Through Motion Sensors: Attacks and Defenses](https://pdfs.semanticscholar.org/aeb3/fc01c0c834b9d64c3cf5c3a1e0e499326dbb.pdf)
* [Smartphone Fingerprinting Via Motion Sensors: Analyzing Feasibility at Large-Scale and Studying Real Usage Patterns](https://arxiv.org/pdf/1605.08763.pdf)

# Leakage/tracking tests

* https://www.bromite.org/detect - Bromite fingerprinting mitigations test page
* https://browserleaks.com/ (most complete/friendly)
* https://panopticlick.eff.org/
* https://audiofingerprint.openwpm.com/
* http://webkay.robinlinus.com/

# Extensions against fingerprinting

* https://github.com/andryou/scriptsafe
* https://github.com/kkapsner/CanvasBlocker