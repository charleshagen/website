---
layout: post
categories: guides
tags: advanced
title: Noise Deep Dive
# pinned: true
caption: Understanding the mathematical basis for noise analysis.
description: >
    Understanding the mathematical basis for noise analysis.
image: 
  path: https://nightphotons.s3.amazonaws.com/assets/img/guides/noise/NoiseArticle.jpg
  srcset: 
    1920w: https://nightphotons.s3.amazonaws.com/assets/img/guides/noise/NoiseArticle.jpg
    960w: https://nightphotons.s3.amazonaws.com/assets/img/guides/noise/NoiseArticle_x0,5.jpg
    480w:  https://nightphotons.s3.amazonaws.com/assets/img/guides/noise/NoiseArticle_x0,25.jpg
sitemap: true
hide_last_modified: true
excerpt_separator: <!--more-->
---
<!--more-->

- this unordered seed list will be replaced by toc as unordered list
{:toc}

## Introduction
Noise is an inevitable and often frustrating aspect of astrophotography. It is the single largest challenge imagers face in the modern day, which is why it is so important to understand it at a fundamental level. This article will delve into the foundations of noise sources in astronomical imaging: you will develop an intuition for where noise comes from, and will build a sturdy mathematical basis to guide objective decisions about how to use your equipment. We will also explore how perception plays into the equation so you can better understand terminology you'll hear in the wild.


<!-- ## Explanation of SNR
Signal is defined as the mean photon flux from the target. 
Noise is simply the deviation from the true average flux that our detectors observe. This can be found statistically. -->

* * *

## Noise Theory
Noise is simply the variation or uncertainty in a measurement. For astrophotography, we care primarily about pixel-to-pixel noise as it relates to constant-signal diffuse structures. This uncertainty can come from many places, but the key insight is that noise is fundamentally probabilistic and independent, and that has strong implications. 

<!-- Photons are a poisson distribution due to their random and discrete nature.

Poisson distribution says that the mean, , is equal to its variance. Meaning the standard deviation of a poisson distribution is .

In this case, the RMS noise of a poisson distribution of photons is equal simply to the standard deviation.

Noise adds in quadrature - Sqrt(Sum(sources^2))

We aren't going to go through the process of deriving this for the time being, but it is just a statistical property that we can use to evaluate noise sources and their contribution
This is important, as 1e-RMS + 1e-RMS ≠ 2e-RMS! A fundamental idea in evaluating noise sources. (It’s 1.41e-)
If you think of a signal with some noise source, sometimes the noise will constructively interfere, sometimes it will destructively interfere.  -->


#### Poisson Distribution

To begin, I want to introduce a specific kind of probability distribution: The Poisson distribution. Poisson describes the probability of independent, constant-average-rate events occurring. Remember this, as it'll be important later! Poisson has a unique property: its mean rate ($$\small{\lambda}$$) is equal to its variance. As with any distribution, its standard deviation is the square root of its variance, here $$\small{\sqrt{\lambda}}$$, and the RMS of its fluctuations is equal to that standard deviation. In simple terms, this means that as the mean rate increases, the spread of probability becomes *wider* or more uncertain.

![Poisson Distribution](https://nightphotons.s3.amazonaws.com/assets/img/guides/noise/Poisson.png){:style="display:block; margin-left:auto; margin-right:auto" width="85%"}

Poisson probability distributions at $$\small{\lambda =}$$ 2.5, 5, 10
{:.figcaption}

### Noise Sources
Noise is generated in countless ways 'underneath the hood' in modern cameras, however, there are some useful abstractions that can be used to classify and group these many sources of noise. We will focus on temporal noise, as widely used techniques such as image calibration and dithering largely mitigate spatial noise.

- #### Shot Noise

    Symbols: $$\small{\sqrt{S_{T}t}, \sqrt{S_{B}t}}$$
    {:.faded}
    
    Shot noise stems from the fact that light is composed of photons which are emitted at a fixed average rate, but with each photon's arrival independent of the others. There are two sources of photon flux in an image - the photons coming from the target itself, $$\small{S_T}$$ and those coming from light pollution, $$\small{S_B}$$. **The stochastic nature of photon detection means that values will follow a [Poisson Distribution](#poisson-distribution)**. This has two primary consequences:

    1. Contrary to what one might expect, brighter objects produce *more* noise. (This is just balanced by the fact that you proportionally also get much greater signal, and thus higher SNR, so it does not *appear* noisier)
    
    2. Fixed rate, unwanted 'signal', like light pollution, can generate a significant amount of noise. In fact, this is often the dominant noise source in astrophotography. While contrast can be recovered in post-processing by simply subtracting off the mean light pollution value, the fluctuations in the poisson distribution, ie. the noise, remains. This is fundamentally why imaging in light pollution produces noisier images than data from dark skies! 

    Because our target signal and light pollution values are average rates, to get their shot noise representations, we multiply by time, $$\small{t}$$, and take the square root for $$\small{\sqrt{S_{T}t}}$$ and $$\small{\sqrt{S_{B}t}}$$ respectively.

- #### Read Noise
    
    Symbol: $$\small{R}$$
    {:.faded}

    Read noise comprises all sources of nose that occur due to the readout of the image. This includes quantization error, random telegraph signal noise, amplifier noise, and some thermal effects like resistor noise (different from thermally generated dark current). Importantly, read noise is completely independent of signal level.

    <p class="note" style="color: rgba(156, 156, 156, 0.7);">
        It has become very popular for camera manufacturers to quote this specification in marketing materials. Oftentimes, quoting the lowest read noise possible on the camera, which is not usually at an appropriate gain mode for imaging. Be sure to double check the manufacturer provided read noise charts to determine the appropriate value for the gain setting you use.
    </p>

- #### Dark Noise
    
    Symbol: $$\small{\sqrt{Dt}}$$
    {:.faded}

    Much like photon shot noise, dark noise is also defined stochastically and follows a [Poisson Distribution](#poisson-distribution). Electrons are freed into the pixel well by the thermal energy of the sensor, indistinguishable from those released by photon detection. This is the mechanism behind "Dark current" ($$\small{D}$$), a fixed average rate of electrons that accumulate in the pixel well without the detection of photon signal. Much like read noise, dark current is independent of signal level.  Because dark current is a rate, to represent dark noise, we multiply by time, $$\small{t}$$ and take the square root for $$\small{\sqrt{Dt}}$$. 

    - Also a form of shot noise, same random distribution of discrete particles, but from primarily thermally generated sources.
    - It’s important to note that dark current is not the same thing as dark noise. Dark noise is the square root of the dark current, just as photon shot noise is the square root of the photon signal.



* * *

### The CCD Equation
<!-- Building the CCD equation from the ground up -->
<!-- Single exposure -->
Let's begin by deriving the 'CCD Equation' for a single exposure (Note, this is still applicable to CMOS). With the symbols above defined, we should first construct the denominator of the signal to noise ratio equation. This is simply the total noise in the system. Because the noise sources are statistically independent, their variances add linearly, which means their standard deviations (RMS values) add in quadrature. ($$\small{\sqrt{a^2 + b^2 + c^2}}$$, etc.)

This means $$\small{1e^{\space\_}_{\small{\text{RMS}}} + 1e^{\space\_}_{\small{\text{RMS}}} \ne 2e^{\space\_}_{\small{\text{RMS}}}}$$ !  **This property is very important.** 


$$
\begin{align*}
    \text{Noise} &= \sqrt{R^2 + \small{\sqrt{Dt}}^2 + \small{\sqrt{S_{T}t}}^2 + \small{\sqrt{S_{B}t}}^2}\\[2em]
                 &= \sqrt{R^2 + Dt + S_{T}t + S_{B}t}\\[2em]
                 &= \sqrt{R^2 + t \cdot (D + S_{T} + S_{B})}
\end{align*}
$$

The total noise of a single exposure.
{:.figcaption}


To complete the CCD equation for a single exposure, only the numerator, or the 'signal' needs to be constructed. It is simply $$\small{S_T \cdot t}$$, - the average signal rate from the target times the exposure time. You may notice that this same variable appears in the denominator, this is because of the poisson relationship discussed above.

$$
\begin{equation}
    \text{SNR}=\frac{S_Tt}{\sqrt{R^2 + t \cdot (D + S_{T} + S_{B})}}
\end{equation}
$$

The total signal to noise ratio of a single exposure.
{:.figcaption}

To now calculate the SNR for an integration, we must make a few assumptions. We will assume that the average target signal rate, dark current rate, read noise, and average light pollution signal rate remain the same. Of course, in the real world, many of these variables can change due to transparency, temperature fluctuations, airmass, and all manner of other factors. For for the purpose of building intuition, we will look at the general case. Let's introduce some new variables into our equation:

- **Sub-exposure Length: $$\small{(t)}$$**\\
    The length of an individual sub-exposure.

- **Sub-exposure Count: $$\small{(n)}$$**\\
    The total number of sub-exposures composing the integration.

- **Integration Time: $$\small{(I)}$$**\\
    The total integration time. $$\small{I = t \cdot n}$$

With these, we can now construct our SNR equation for the integrated case: We multiply our target signal by our sub-exposure count, $$\small{n}$$, and multiply our entire single-frame noise in quadrature with our sub-exposure count, $$\small{n}$$.

$$
\begin{align*}
    \text{SNR}_{\text{int}} &= \frac{n \cdot S_Tt}{\sqrt{ n \cdot \sqrt{R^2 + t \cdot (D + S_{T} + S_{B})}^2}}\\[2em]
                            &= \frac{n \cdot S_Tt}{\sqrt{ n \cdot (R^2 + t \cdot (D + S_{T} + S_{B}))}}\\[2em]
                            &= \frac{n \cdot S_Tt}{\sqrt{ nR^2 + nt \cdot (D + S_{T} + S_{B})}}\\[2em]
                            &= \frac{I \cdot S_T}{\sqrt{ nR^2 + I \cdot (D + S_{T} + S_{B})}}\\[2em]

\end{align*}
$$


<!-- $$
\begin{align*}
    \text{SNR}_{\text{int}} &= \frac{\sum_{i=1}^n S_{T,i} t}{\sqrt{ \sum_{i=1}^n(\sqrt{R^2 + D_{C,i}t + S_{T,i}t + S_{B,i}t})^2}}\\[2em]
                            &= \frac{n\bar{S}_T t}{\sqrt{ n(R^2 + \bar{D}_Ct + \bar{S}_Tt + \bar{S}_Bt)}}\\[2em]
                            &= \frac{I\bar{S}_T}{\sqrt{ (\frac{IR^2}{t} + I\bar{D}_C + I\bar{S}_T + I\bar{S}_B)}}\\[2em]
                            &= \frac{\sqrt{I} \times \bar{S}_T}{\sqrt{ (\frac{R^2}{t} + \bar{D}_C + \bar{S}_T + \bar{S}_B)}}\\[2em]
\end{align*}
$$ -->

Derivation from the definition of noise to demonstrate Read noise's relationship with exposure time for an integration.
{:.figcaption}

Let's analyze our new equation and see what insights we can extract. 
  1. If we ignore the read noise component, we can see that our SNR improves by roughly $$\small{I / \sqrt{I}}$$, or simply $$\small{\sqrt{I}}$$ - the square root of the integration time. Thus, quadrupling your integration time, will result in an SNR improvement of roughly 2x. This is where the idea of 'diminishing returns' comes from. The difference between 1 hour and 2 hours of total integration is the same difference between 100 hours and 200 hours. However, these diminishing returns do not "start" at some point, rather, they begin immediately! Every exposure contributes less to the final SNR than the last, starting after the first exposure.

  2. The variable $$\small{n}$$ - sub-exposure time - is still left in the denominator. This tells us that for two images of the same total integration, the image using longer sub-exposures will yield a result with a higher SNR. Notably, $$\small{n}$$ only affects our read noise. This is because we need to integrate *more* frames of a shorter exposure length to achieve the same total integration, sampling the read noise more times in the process. 

  3. Even if we had a camera with zero read noise, zero dark current, and were imaging in an environment with zero light pollution, the resulting SNR does not approach infinity. The SNR is still determined by the brightness of the target and the integration time - a result entirely from quantum physics. As we will see in upcoming examples, this noise from the target itself is very substantial! This tells us that noise is fundamental. No amount of equipment, nor darkness of skies will allow for truly noiseless images.


### Noise Contribution

One last piece of theory before moving onto the examples: How do we know how much each noise component is contributing to our total noise profile? Since our noise sources are added in quadrature, we cannot just divide each source by the total noise to determine the contribution. Instead we need to think about each noise source's fractional contribution ($$\small{f}$$) to the total noise *power*. To do this, we'll take the variance of the noise source we are interested in, $$\small{\sigma_i^2}$$, and divide by the total variance, $$\small{\sigma_{total}^2}$$

$$
\begin{equation}
    f_i=\frac{\sigma_i^2}{\sigma_{total}^2}
\end{equation}
$$

For example, the fractional contribution of read noise, would look like this:

$$
\begin{equation}
    f_R=\frac{R^2}{R^2 + t \cdot (D + S_{T} + S_{B})}
\end{equation}
$$



### Examples

Finally, we will review a couple of examples, putting the theory into practice. Play around with the sliders available to you in each example to see how modifying these parameters changes the relative contributions. To prime your intuition, we are looking to shift our noise sources away from parameters we have control over and onto those which we don't. Specifically, we want to aim to minimize dark and read noise as much as is feasible. 

* * * 

**Example 1 - High Light Pollution \| Broadband**

You're in an urban, inner-city environment. Totally unsuited for broadband imaging. What happens if you give it a shot anyway? This is representative of imaging a bright target like M31 in broadband.

{% include noise-plotter.html
    exposure=60          lock_exposure=false
    read_noise=1.58      lock_read_noise=false
    target_flux=1.2      lock_target_flux=true
    light_pollution=72   lock_light_pollution=true
%}

In especially bright skies, tuning these parameters does little to nothing to the noise profile of the stack, however that does not mean you should use just any settings. In this situation it makes the most sense to use as long of sub-exposure lengths as possible to minimize the number of frames that need to be stacked and stored. For the same reason, it can also make sense to change the gain setting down to a lower value, allowing for longer exposures at the cost of a negligible increase to read noise. Minimizing the number of sub-exposures in the stack will also reduce how much time is spent dithering, making for a more efficient use of time.

* * * 

**Example 2 - Low Light Pollution \| Bright Broadband**

In this example we are imaging the exact same target as before, a bright broadband target like M31. However, this time we are in skies that are 5 magnitudes darker: A very nice dark sky site.  

{% include noise-plotter.html
    exposure=120            lock_exposure=false
    read_noise=1.58         lock_read_noise=true
    dark_current=0.0037     lock_dark_current=false
    target_flux=1.2         lock_target_flux=true
    light_pollution=0.72    lock_light_pollution=true
%}

Similar story as in Example 1 - Unless the exposure is set dramatically low, shot noise remains the dominant noise source. So we come to a similar conclusion as last time. We might as well use as long of an exposure as we can get away with so that we don't have to store or stack as much data. While we're at it, we might as well set the cooler low on the camera to minimize hot pixels, even if the dark current isn't contributing much to our noise profile.

* * * 

**Example 3 - Low Light Pollution \| Faint Narrowband**

Narrowband dramatically reduces the effective light pollution rate. This allows us to image much fainter objects, even from dark skies, but also shifts more pressure onto read and dark noise. This example is representative of a faint narrowband target that is up during summer when it's hard to cool below 0°C. 

{% include noise-plotter.html
    exposure=1800           lock_exposure=false
    read_noise=1.58         lock_read_noise=true
    dark_current=0.0037     lock_dark_current=true
    target_flux=0.00021     lock_target_flux=true
    light_pollution=0.0035  lock_light_pollution=true
%}


At about 600s exposure time, read noise becomes the dominant noise source, and much below that, it is highly dominant. Even with the longer exposures, there is still a significant amount of dark noise contributing to the total. In this situation, one should consider very long exposures to suppress the contribution of read noise and more aggressive cooling to push down the dark noise contribution.  

* * * 

**Example 4 - Free For All!**

{% include noise-plotter.html %}

* * * 

<!-- ==== WORK NEEDED BELOW THIS LINE ================================================================== -->

## Noise Perception 

We have talked a lot about the mathematical foundation for SNR and noise, but we haven't talked much about the implications within an image. Intuitively, we know that higher SNR is better, but is that always true? Unfortunately, the numbers can be deceiving and it is often not as clear cut as it looks on the surface.


Consider this example. Shown are six disks, all 2x different in diameter from their neighbors, but with the exact same surface brightness and the exact same per-pixel SNR. If we were to only consider the per-pixel SNR, we would assume that each of these disks should be equally perceptible. However, that is clearly not the case. Had I not said that there were six, you could be forgiven for not even seeing the rightmost disk. 

![Same-SNR Circles](https://nightphotons.s3.amazonaws.com/assets/img/guides/noise/same_brightness_noise.png){:style="display:block; margin-left:auto; margin-right:auto" width="85%"}

Six equal-surface-brightness disks in a noisy field.
{:.figcaption}




To double the sampling, I find that you need about $$\small{\sqrt{2}}$$ less surface brightness in the same noise environment to yield an image with the same *perceptibility*. If this image were downsampled to the same scale as the reference, perceptibility would increase beyond the original reference, however. This has implications for optic selection. As compared to a given reference system, doubling the sampling would require an aperture $$\small{2^{1.5}}$$ times larger. For example, comparing a 50mm f/5 system to one that produces twice as fine sampling would require an 85mm f/6 scope with the same detector.  
{:.note}




Similarly, if we had six telescopes imaging the same target, say, a 400mm, 200mm, 100mm, 50mm, 25mm, and a 12.5mm telescope, all at f/4 imaging the same target (this generic disk), we would expect to see these exact same results. The largest disk on the left is clearly discernable  

The key bit we have been missing to this point is the size of the object we are interested in, specifically, how large the object is on our detector. Very large objects with low surface brightnesses can be observed rather easily, but objects that are both faint and small are markedly harder to detect. 


For larger features, unless you downsample, you will need more signal to see it as the same SNR as 


### The *f*-ratio Trap 






* * * 
## Equipment Applications
- The colder your sensor, the better. If you have a camera that does not suffer from amp glow, there’s no reason not to cool it as much as possible. Thermoelectric coolers are designed to run continuously and will generally only degrade if exposed to temperatures higher than their rated maximum operating temperature. Run your camera cold!
(I use NINA to automatically determine the coldest temperature that my camera will be able to reach on a given night given the ambient temperature, so it’s always running at peak performance)
- More longer exposures are better, especially for fainter objects in the frame. Disproportionately so. If you are imaging something really faint, use as long of exposures as possible.
- Where possible, you should try to minimize read noise by selecting an appropriate gain, especially for narrowband. 
### System Optical Throughput 
### OSC vs. Mono
### Continuum Contamination 
### Gain Settings
- Unity Gain is meaningless and rarely coincides with useful ranges of the sensor. Unity simply means 1 e- results in 1 DN which has no impact on performance.
- Look for high gain conversion drops, this is evident in a drop in read noise and usually a spike in Dynamic Range.
- Dynamic range isn't perfect, noise does not scale linearly. For broadband, this might be fine.
- On-paper specifications are important, but testing is important. Look at your linear images to see what’s saturating the sensor. If you cant get sub lengths you want with a certain gain setting, it might be time to change it.
- When shooting broadband in high light pollution or if using fast optics in lower light pollution, there are benefits to reducing gain in the event that your exposure time is limited by clipping at some higher gain. 0 Gain on most astro cameras will have a better dynamic range than the high conversion gain switch point which will, in some cases, provide very small benefits to noise, but will undoubtedly massively reduce the number of total subs you need to collect, saving on storage obligation and stacking times.

* * * 


Sources:
https://uasal.github.io/spacehardwarehandbook-public/reports/CMOS/CMOS_Noise_Sources.pdf
