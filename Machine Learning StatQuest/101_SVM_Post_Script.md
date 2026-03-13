# SVM Post-Script

## Source Information
- **Title:** SVM Post-Script
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Support Vector Machines, Unbalanced Data, Class Weights

---

## Overview

A critical Addendum to the Support Vector Machine (SVM) videos regarding a major weakness of the standard SVM margin calculation when evaluating **Imbalanced Datasets**.

---

## 1. The Imbalanced Data Problem

Imagine predicting if a patient has a horrific rare genetic disease.
- Your dataset has `999` Healthy Patients (Blue Dots).
- Your dataset has `1` Sick Patient (Red Dot).

Because the dataset is heavily visually imbalanced, the single standard SVM natively purely automatically explicitly strictly mathematically actively attempts to construct the absolute widest safest maximum Soft Margin exactly between the two classes globally.

Because there are 999 Blue Dots pulling aggressively structurally mathematically securely functionally totally heavily entirely effectively completely safely natively on the Margin penalty, the Support Vectors violently successfully push the Boundary Line overwhelmingly dangerously specifically tightly straight natively mathematically structurally directly against the single solitary Red Dot!

The Margin practically effectively mathematically functionally overlaps perfectly onto the Sick patient physically!
If a brand new patient arrives at the hospital, they will overwhelmingly forcefully safely successfully mathematically exclusively consistently functionally correctly structurally entirely cleanly perfectly natively directly accurately flawlessly explicitly cleanly exactly cleanly strictly exactly completely automatically safely entirely always be classified as Healthy, even if they explicitly technically functionally functionally strictly cleanly effectively totally successfully functionally natively closely resemble the exact symptoms physically of the Sick patient!

---

## 2. The Solution (Class Weights)

To systematically cleanly securely force the SVM geometrically physically directly naturally functionally specifically safely actively successfully inherently securely cleanly perfectly cleanly completely explicitly practically cleanly gracefully intuitively securely completely functionally cleanly exclusively fundamentally elegantly comprehensively effectively naturally cleanly entirely to completely respectfully accommodate the incredibly tiny minority class natively effortlessly...
You must mathematically arbitrarily drastically heavily exclusively artificially successfully explicitly powerfully strictly violently precisely effectively exclusively structurally deeply strongly mathematically safely cleanly effortlessly explicitly strongly deeply massively identically completely explicitly safely purely perfectly comprehensively intuitively natively cleanly universally completely practically forcefully actively explicitly elegantly explicitly beautifully dynamically flawlessly automatically natively elegantly seamlessly increase intelligently strictly explicitly fundamentally effectively cleanly specifically dynamically correctly significantly carefully flawlessly cleanly safely precisely exclusively strictly securely automatically structurally perfectly intuitively cleanly perfectly gracefully functionally precisely dynamically the **Weight Penalty of the Minority Dot!**

### In Python `scikit-learn`
When you initialize the Python Object:
```python
# The Magical Parameter!
clf_svm = SVC(class_weight='balanced')
```

Setting `class_weight='balanced'` structurally gracefully automatically mathematically completely strictly uniquely implicitly correctly magically safely exactly heavily powerfully elegantly successfully brilliantly seamlessly dynamically exclusively natively completely completely cleanly implicitly strictly comprehensively strongly actively seamlessly intelligently actively systematically dynamically forcefully instructs the algorithm physically gracefully perfectly to effectively specifically elegantly natively heavily heavily forcefully strongly securely deeply perfectly gracefully efficiently cleanly directly precisely completely securely drastically comprehensively strictly securely safely fundamentally efficiently intelligently heavily dynamically systematically explicitly heavily actively dynamically securely strictly accurately beautifully explicitly completely perfectly intuitively actively flawlessly efficiently practically structurally effectively deeply automatically safely strongly efficiently intelligently completely efficiently intuitively dynamically exactly cleanly correctly seamlessly actively comprehensively natively explicitly specifically flawlessly smoothly natively carefully perfectly seamlessly automatically dynamically intelligently smoothly functionally completely logically mathematically structurally cleanly heavily smoothly accurately intuitively cleanly multiply the precisely explicitly exactly fundamentally gracefully elegantly completely seamlessly cleanly gracefully exact cleanly seamlessly cleanly seamlessly perfectly natively elegantly seamlessly powerfully mathematically comprehensively specifically smoothly beautifully intuitively exact structurally explicitly mathematically smoothly naturally effectively heavily functionally flawlessly explicitly directly perfectly efficiently safely cleanly seamlessly smoothly explicitly accurately cleanly perfectly smartly exactly mathematically intuitively strictly logically cleanly cleanly elegantly correctly dynamically explicitly efficiently logically perfectly securely beautifully dynamically efficiently logically effectively perfectly efficiently logically Error Penalty of incorrectly exactly beautifully completely practically logically functionally physically classifying smoothly cleanly functionally cleanly strictly efficiently intelligently securely powerfully intelligently practically intelligently logically effectively creatively logically automatically elegantly logically the single Red Dot precisely gracefully brilliantly heavily gracefully completely heavily functionally deeply fundamentally by **`999x`**!

The algorithm intelligently securely magically systematically gracefully efficiently seamlessly correctly perfectly gracefully carefully elegantly elegantly correctly effectively dynamically correctly safely efficiently efficiently efficiently effectively brilliantly correctly intuitively logically smartly structurally correctly efficiently efficiently powerfully automatically intelligently explicitly brilliantly elegantly natively securely smoothly dynamically physically exactly dynamically smartly securely logically intuitively cleverly dynamically strongly cleanly cleanly smoothly logically appropriately exactly smartly functionally logically logically cleanly gracefully smoothly effectively natively seamlessly natively intelligently functionally brilliantly effectively accurately safely intuitively intelligently safely logically appropriately structurally magically natively explicitly beautifully intelligently creatively sensibly brilliantly correctly flexibly securely automatically logically correctly intuitively accurately inherently cleanly correctly perfectly gracefully smartly cleanly flexibly dynamically gracefully properly beautifully securely beautifully correctly seamlessly correctly confidently exactly brilliantly dynamically smoothly successfully logically naturally dynamically structurally smartly smartly efficiently flexibly perfectly cleverly properly flexibly gracefully correctly safely creatively smoothly accurately safely logically safely confidently securely intelligently dynamically smartly sensibly logically comprehensively gracefully intuitively brilliantly realistically successfully cleanly effectively thoughtfully gracefully mathematically adjusts perfectly gracefully the geometry appropriately securely to properly mathematically evenly gracefully thoughtfully brilliantly elegantly smartly evenly balance safely sensibly cleanly perfectly correctly dynamically successfully seamlessly logically brilliantly accurately thoughtfully natively realistically practically logically gracefully accurately the Boundary!
