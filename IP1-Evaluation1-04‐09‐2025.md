<h2 data-start="154" data-end="165">Overview</h2>
<p data-start="166" data-end="456">FigmaXR moves traditional mobile UI testing into XR so participants hold a virtual phone, tablet or laptop at true-to-use scale while lighting and background vary. In IP1 I checked whether the prototype is usable enough for people to judge interface visibility without heavy moderator help.</p>
<h2 data-start="458" data-end="491">Objective and success criteria</h2>
<p data-start="492" data-end="810">Validate that the prototype is easy to learn, gives clear feedback, keeps errors low, and lets participants progress with minimal prompting. I considered it a pass if the IUQ-12 total mean reached 4.0 out of 5, each subscale A B C reached 3.5, and at least eighty percent completed the core flow with little prompting.</p>
<h2 data-start="812" data-end="821">Method</h2>
<p data-start="822" data-end="1026">Scripted tasks with think-aloud, then the IUQ-12 usability questionnaire and a short interview. Measures included item scores, completion yes or no, number of prompts, obvious mis-clicks and short quotes.</p>
<h2 data-start="1028" data-end="1053">Participants and setup</h2>
<p data-start="1054" data-end="1258">Five participants with mixed XR familiarity (L 1, M 3, H 1) used a desktop build with holdable devices, an environment switch and a lighting slider. Sessions ran in class and each took about five minutes.</p>
<h2 data-start="1260" data-end="1285">Results — quantitative</h2>
<ul data-start="1286" data-end="1461">
<li data-start="1286" data-end="1308">
<p data-start="1288" data-end="1308">Completion: 5 of 5</p>
</li>
<li data-start="1309" data-end="1330">
<p data-start="1311" data-end="1330">Prompts: median 4</p>
</li>
<li data-start="1331" data-end="1461">
<p data-start="1333" data-end="1461">IUQ-12 means: Total 3.63; A 3.96 Learnability and Controls; B 3.13 Feedback and Visibility; C 3.60 Efficiency Errors and Comfort</p>
</li>
</ul>
<p data-start="1463" data-end="1477"><strong data-start="1463" data-end="1477">Item means</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
I1 | I2 | I3 | I4 | I5 | I6 | I7 | I8 | I9 | I10 | I11 | I12
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
4.2 | 4.4 | 3.4 | 4.0 | 3.8 | 4.0 | 2.4 | 3.0 | 3.4 | 3.2 | 4.4 | 3.4

</div></div>
<p data-start="1687" data-end="1807">Two of five participants reached a total mean of at least four. The weakest single item was I7 screen legibility at 2.4.</p>
<h2 data-start="1809" data-end="1833">Results — qualitative</h2>
<p data-start="1834" data-end="2281">Short interviews echoed the numbers. Participants described difficulty aiming when picking up and putting down devices, weak on-device legibility across contrast, size and lighting, and unclear or busy controls. One person asked to place devices freely instead of snapping back. Example fragments include “hard to aim items to choose and put down”, “enhance contrast”, “adjust screen size”, “change room could be more clear” and “so many buttons”.</p>
<h2 data-start="2283" data-end="2300">Interpretation</h2>
<p data-start="2301" data-end="2591">The prototype is learnable and comfortable, but not yet self-explanatory. People finish the flow but rely on guidance, and legibility on device screens is the main blocker. Feedback and visibility cues do not yet make core controls obvious, which limits independent progress and confidence.</p>
<h2 data-start="2593" data-end="2611">Changes for IP2</h2>
<ul data-start="2612" data-end="3239">
<li data-start="2612" data-end="2808">
<p data-start="2614" data-end="2808">Raise legibility by exporting higher-resolution Figma frames, improving texture filtering, slightly enlarging the device screen, and starting from a readable lighting preset with a quick reset</p>
</li>
<li data-start="2809" data-end="2970">
<p data-start="2811" data-end="2970">Reduce hesitation with gentle micro-prompts, a clearer environment switch with a label icon and soft highlight, stronger pickup feedback and larger colliders</p>
</li>
<li data-start="2971" data-end="3046">
<p data-start="2973" data-end="3046">Consider a free-place option so devices can stay where users leave them</p>
</li>
<li data-start="3047" data-end="3239">
<p data-start="3049" data-end="3239">Tighten the method with a standardized think-aloud reminder, a time-boxed lighting adjustment step and a single immediate legibility rating plus an optional two-alternative readability check</p>
</li>
</ul>
<h2 data-start="3241" data-end="3269">Reflection and next steps</h2>
<p data-start="3270" data-end="3750">Scripted tasks and the IUQ-12 produced a clear baseline, and the interviews explained where people hesitated. Time pressure led to more prompting than ideal, and ad-hoc clarifications likely affected items about hesitation and errors. I will implement the changes above and rerun the same questionnaire with the added legibility check, expecting overall usability to reach a solid pass, visibility to improve and most participants to complete the flow with little or no prompting.</p>
<h2 data-start="3752" data-end="3773">Data and artefacts</h2>
<ul data-start="3774" data-end="4072">
<li data-start="3774" data-end="3884">
<p data-start="3776" data-end="3884">Raw data in <strong data-start="3788" data-end="3821">EvaluationResult1_Rawdata.pdf</strong> with scanned IUQ-12 sheets, interview notes and observations</p>
</li>
<li data-start="3885" data-end="3993">
<p data-start="3887" data-end="3993">Aggregated data in <strong data-start="3906" data-end="3934">IUQ12_results_filled.csv</strong> with item scores, prompts, completion and computed means</p>
</li>
<li data-start="3994" data-end="4072">
<p data-start="3996" data-end="4072">Instruments: the IUQ-12 questionnaire and the moderator script used in class</p>
</li>
</ul>
<h2 data-start="4074" data-end="4102">AI and sources disclosure</h2>
<p data-start="4103" data-end="4605">I used ChatGPT GPT-5 Thinking to draft and refine the testing plan, IUQ-12 wording, the moderator script and evaluation prose, and I used Claude for small Unity C# suggestions such as raycast pickup logic, binding a lighting slider, simple environment switch handling and an optional audio fade coroutine. I reviewed, modified and verified all outputs and did not rely on AI for autonomous code or asset generation. I also used a Pixso JPG for the device screen mockup and credited it in my submission.</p>