Bromite aims at reducing leaked information and in some cases it randomises high-entropy measured values to prevent precise fingerprinting; this means that websites you visit will find it harder to calculate the same fingerprint from your browser/device because it changes every time the document is rendered.

Current features of Bromite which have impact on browser fingerprinting:
* no battery API information is returned
* User-Agent does not contain phone model and build identifier but rather a hard-coded model
* some AudioContext functions are disabled
* sub-channel color data for canvas and WebGL canvas is randomised
* rectangle and text measurements are randomised

# Further reads

* https://github.com/bslassey/privacy-budget
* https://wiki.mozilla.org/Fingerprinting
* https://www.chromium.org/Home/chromium-security/client-identification-mechanisms
* More links here: https://amiunique.org/links
* https://hal.inria.fr/hal-01527580/file/fprandom-essos17.pdf
* http://www.www2015.it/documents/proceedings/proceedings/p820.pdf
* http://www.gsd.inesc-id.pt/~mpc/pubs/fingerprinting-trustcom2016.pdf
* [Tracking Mobile Web Users Through Motion Sensors: Attacks and Defenses](https://pdfs.semanticscholar.org/aeb3/fc01c0c834b9d64c3cf5c3a1e0e499326dbb.pdf)
* [Smartphone Fingerprinting Via Motion Sensors: Analyzing Feasibility at Large-Scale and Studying Real Usage Patterns](https://arxiv.org/pdf/1605.08763.pdf)

# Leakage/tracking tests

* https://www.bromite.org/detect - Bromite fingerprinting mitigations test page (not a score)
* https://browserleaks.com/ (most complete/friendly)
* https://panopticlick.eff.org/
* https://audiofingerprint.openwpm.com/
* http://webkay.robinlinus.com/

# Extensions against fingerprinting

* https://github.com/andryou/scriptsafe
* https://github.com/kkapsner/CanvasBlocker