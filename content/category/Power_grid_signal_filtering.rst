Power grid signal filtering
###########################

:date: 2026-11-03 02:00
:tags: cybersecurity, diy, it, hacking, health
:category: cybersecurity, diy, it, hacking, health
:slug: Power grid signal filtering
:authors: Klimenko Maxim Sergievich
:summary: Power grid signal filtering

###########################

With time I get a necessity to make a better signal for power supply, because of "harmonics users", different kind of "protection", I`m IDK who make a continuous phase signal like at images about waveform with fault ground issue, because of this I decide to research this question, my ideas about filter design start their way from point about impedance for LF at power lines and circuits for creating that, and I found beautiful blog about professional power grids and their development. That people propose to use a filter with 3 orders, its very simple can be integrated in my current HF filter, I use this just with Y capacitors in past, its a problem, and he modulated by a signal on the neutral wire that generated somewhere outside. That must be resolved too. As I find, world and businesses already have a solutions for this problems

Result on scheme:

.. image:: images/photo_2026-12-03_02-02-28.jpg
           :align: left

Result in life:

.. image:: images/2026-12-02-20-35-51-045.jpg
           :align: left

.. image:: images/2026-12-02-20-35-57-032.jpg
           :align: left

.. image:: images/2026-12-02-20-36-01-875.jpg
           :align: left

.. image:: images/2026-12-02-20-36-04-532.jpg
           :align: left

.. image:: images/2026-12-02-20-36-20-554.jpg
           :align: left

My appartment, still on different types of "legal warfare":

.. image:: images/2026-12-02-20-36-56-685.jpg
           :align: left

.. image:: images/2026-12-02-20-37-03-731.jpg
           :align: left

.. image:: images/2026-12-02-20-37-13-036.jpg
           :align: left

And neutral line at input/output for the appartment:

.. image:: images/2026-12-02-20-37-43-707.jpg
           :align: left


Repository with scheme:
https://github.com/asciiscry3r/phaseshiftfilter

#########
Resources
#########

https://powerquality.blog/2023/06/16/single-line-to-ground-fault-detection-for-unit-generator-transformer-based-on-wavelet-transform-and-neutral-networks/

https://powerquality.blog/2022/01/25/can-neutral-currents-such-as-the-3rd-harmonic-be-reduced-by-the-use-of-3rd-harmonic-blocking-filters/

https://powerquality.blog/2021/11/22/what-ill-effects-do-harmonics-created-by-the-computer-power-supplies-have-on-themselves/

https://powerquality.blog/2023/08/18/low-voltage-harmonic-filter-design/

https://powerquality.blog/2023/07/14/difference-between-grounding-and-earthing/

https://powerquality.blog/2023/06/30/harmonic-mitigation-using-phase-shifting-transformers-and-harmonic-filters/

https://powerquality.blog/2023/04/25/five-ways-to-reduce-harmonics-in-circuits-and-power-distribution-systems/

https://powerquality.blog/2023/03/07/solutions-to-mitigate-harmonics/

https://powerquality.blog/2022/06/15/general-reference-utility-capacitor-switching/

https://www.google.com/search?q=Manhattan-style+circuit+board+&sca_esv=c2ee1e41de1ba409&biw=2134&bih=1030&sxsrf=AKL5yDjbvX26wGKH9p12PqDd8thljeEtJA%3A1796240837723&ei=xXUQa5fVK-2nwPAP__OREA&uact=5&oq=Manhattan-style+circuit+board+&gs_lp=Egxnd3Mtd2l6LXNlcnAiHk1hbmhhdHRhbi1zdHlsZSBjaXJjdWl0IGJvYXJkIDIGEAAYFhgeMgsQABiABBiKBRiGAzIIEAAYgAQYogQyCBAAGIAEGKIEMggQABiABBiiBDIIEAAYgAQYogRIsCFQpAtYxxdwBHgAkAEAmAGeAaABoQKqAQMwLjK4AQPIAQD4AQH4AQKYAgWgAsUBqAIQwgIKEAAYRxjWBBiwA8ICBxAjGOoCGCfCAhcQABiABBiKBRiRAhjnBhjqAhi0AtgBAZgDD_EFmPmPWs00axCIBgGQBgi6BgYIARABGAGSBwM0LjGgB7MIsgcDMC4xuAeLAcIHBTItMi4zyAcxgAgB&sclient=gws-wiz-serp#sv=CAMSYBoyKhBlLXZjajNTQmduOHJDaEZNMg52Y2ozU0JnbjhyQ2hGTToObDF4NE5kV0xwMGVjcE0gBCokCg5jWFZrVkNBNlpCSlFDTRIQZS12Y2ozU0JnbjhyQ2hGTRgAMAFQBRgHIMelxrgMSggQAhgBIAIoAQ
