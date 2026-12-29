# Modular LaTeX Templates

Replace bracketed prompts with verified details from the manuscript and remove unused lines.
The commented examples are fictional. Keep each sentence on its own source line.
The math example uses `amsmath` and `amsfonts`. The table uses `booktabs`.

---

## 1. Abstract Template (`10_abstract.tex`)

```latex
\begin{abstract}
% Broad context: 1 sentence establishing the domain
[Domain or technology] plays a central role in [high-level application].
% Current state / motivation: 1 sentence on promise
[Explain what current systems allow users to do.]
% The gap: 1-2 sentences on what current systems lack
However, existing methods remain limited to [current constraint], and suffer from [key drawback].
% The goal: 1 sentence - pure objective, no method details
Our goal is to [high-level objective without naming the method].
% The approach: 1-2 sentences
To this end, we introduce a [formulation / differentiable framework / physical system] that [core mechanism].
% Empirical validation: 1-2 sentences
[Report the main finding, the comparison and the conditions tested.]
% Balanced takeaway: 1 concluding sentence
[Explain how the main trade-off limits the application.]
\end{abstract}
```

---

## 2. Introduction Template (`20_intro.tex`)

```latex
\section{Introduction}
\label{sec:intro}

% =========================================================================
% 1. MOTIVATION (The Funnel)
% =========================================================================
% Start broad: accessible domain importance or intuitive analogy
[General problem] is a foundational challenge in [robotics / graphics / geometry processing].
A common setting involves [standard scenario or physical analogy].
% Narrow the funnel
Within this domain, [dominant paradigm] has become the primary way to achieve [primary function].
% The gap
However, [identify the core limitation of current practice].
While effective in simplified settings, existing techniques remain difficult to deploy when [complicating condition].

% =========================================================================
% 2. GOAL (Pure Objective)
% =========================================================================
% Do NOT name the specific algorithm, solver, or implementation tool here.
Our goal is to [enable / devise / achieve high-level objective].

% =========================================================================
% 3. CHALLENGE (Preempt Dismissal)
% =========================================================================
% Explain why naive or off-the-shelf tools fail
The challenge lies in [primary physical, geometric, or computational bottleneck].
First, [explain hurdle 1, e.g., non-uniqueness, scaling, or physical coupling].
Second, [explain hurdle 2, e.g., latency, calibration cost, or geometric distortion].
Existing alternatives often rely on [heuristic / sampling / dense] approximations.
However, these approaches [explain why they are costly, fragile, or slow].

% =========================================================================
% 4. APPROACH (Direct Remedy)
% =========================================================================
To this end, we develop a [method / simulator / system] that [core conceptual idea].
By [key technical mechanism], we decouple [component A] from [component B].
This yields [favorable property or computational guarantee].

% =========================================================================
% 5. CONTRIBUTIONS (Focused Trio)
% =========================================================================
Our main contributions are:
\begin{enumerate}
    \item \textbf{[Foundational model or system]}: A [formulation / physical system / differentiable model] for [core problem].
    \item \textbf{[Algorithmic or study pipeline]}: A [method / real-time pipeline / study protocol] that [addresses key challenge].
    \item \textbf{[Empirical validation]}: Evaluation across [physical hardware / user study / benchmark suite], with [main finding and its scope].
\end{enumerate}

% =========================================================================
% 6. CLOSING PREVIEW (No roadmap paragraph!)
% =========================================================================
[Preview the strongest supported finding and its scope.]
```

---

## 3. Related Work Template (`30_related_work.tex`)

```latex
\section{Related Work}
\label{sec:related_work}

% Dry positioning: the work is the subject, not the authors.
% One verb covers multiple citations. No subsections.

Early work on [topic X] focused on [pioneering approaches]~\cite{ref1,ref2}.
More recently, attention has shifted toward [modern variants]~\cite{ref3,ref4}.
While effective for [standard setting], these methods assume [limiting assumption], which restricts their use in [our domain].

Within [sub-field], previous work explored [technique] to address [issue]~\cite{ref5,ref6}.
Empirical studies also examined the effects of [relevant phenomenon]~\cite{ref7,ref8}.
[Describe the documented limitation relevant to this problem.]

% Explicit closest-work comparison
Two recent works~\cite{PaperA,PaperB} are particularly close to ours.
Both address [similar problem setting] using [shared paradigm].
The first method assumes [assumption of PaperA]~\cite{PaperA}.
The second method handles [setting of PaperB] under [assumption]~\cite{PaperB}.
[State the specific difference from each method and any additional assumptions.]
```

---

## 4. Method Template (`40_method.tex`)

```latex
\section{Method}
\label{sec:method}

\subsection{Overview}
The system comprises [key components] (Fig.~\ref{fig:overview}).
Our setting involves [physical workspace or mathematical domain].
Given [inputs], our objective is to compute [outputs] satisfying [governing constraint].

\subsection{Toy example and intuition}
To illustrate the core mechanism, consider a minimal low-dimensional case: [describe 1D or 2D toy example].
How can we [pose guiding question]?
If we assume [simplifying property], then [concise derivation].
This toy case highlights that [core geometric or physical insight].

\subsection{Formal formulation}
Let $x \in \mathbb{R}^n$ and $u \in \mathbb{R}^m$ denote [state and control variables].
We formulate the optimization problem as
\begin{equation}
    \min_{u} \; \mathcal{E}(x, u) \quad \text{s.t.} \quad \mathcal{C}(x, u) \leq 0.
\end{equation}

% Numbered rationales for design choices
Why set [parameter $\alpha = \alpha_0$]?
[State when and how the authors chose the value, if documented.]
% Give only the reasons the authors used.
First, [geometric or physical rationale].
Second, [hardware or numerical stability bound].
Third, [empirical or perceptual consideration].
```

---

## 5. Results Template (`50_results.tex`)

```latex
\section{Results}
\label{sec:results}

% 1. Implementation details and setup
We evaluate our method on [hardware specs, OS, CPU/GPU, RAM].
The solver is implemented in [language/framework] using [core libraries].
[Report the parameter settings and any exceptions.]
% Include a code or data availability statement only if the authors confirm it.

% 2. Structured evaluation with run-in bold heads
% Use hypothesis labels only for prespecified hypotheses.
\subsection{Main hypotheses}

\noindent\textbf{H1, [primary outcome].}
[Name the conditions, the outcome measure and its units.]
[Report the estimate, uncertainty and analysis used.]
% Fictional example for style only.
% Mean clearance error fell from 4.6 to 2.1 cm with adaptive guidance.

\noindent\textbf{H2, [secondary outcome].}
[Report the second comparison and its uncertainty.]
% Fictional example for style only.
% Mean tangential error was 1.2 cm without guidance and 1.1 cm with adaptive guidance.

\begin{table}[t]
\centering
\caption{[Outcome by condition, units and summary statistic.]}
\label{tab:comparison}
\begin{tabular}{lccc}
\toprule
Metric & [Baseline] & [Variant A] & [Variant B] \\
\midrule
{}[Outcome (unit)] & [Estimate] & [Estimate] & [Estimate] \\
% Fictional example only. The entries give means and standard deviations.
% Clearance error (cm) & $4.6 \pm 2.9$ & $2.8 \pm 1.4$ & $2.1 \pm 0.8$ \\
\bottomrule
\end{tabular}
\end{table}

\subsection{Further analysis}
[Describe the additional analysis and the range tested.]
[Report the observed trend and its limits.]
% Fictional example only.
% Solve time grew roughly linearly over the range of constraint counts we tested.
```

---

## 6. Discussion & Conclusion Template (`60_conclusion.tex`)

```latex
\section{Discussion}
\label{sec:discussion}

\subsection{Interpretation}
[Identify the observation that needs an explanation.]
[Explain the proposed mechanism and any plausible alternatives.]
% Fictional example only.
% Error fell most along the corridor normal.
% The direction of the applied force may explain this pattern.
% We could not isolate the effects of practice or movement speed.

\subsection{Design implications}
[Explain when the finding matters in practice.]
[State the cost or trade-off under those conditions.]

\subsection{Limitations}
[Describe the main limitation and the conclusions it affects.]
% Fictional example only.
% The distance map assumes fixed brackets.
% Moving a bracket during assembly would invalidate the map.

\section{Conclusion}
\label{sec:conclusion}
% Keep the conclusion to one or two sentences.
[State what the evidence establishes within the tested conditions.]
[Identify a remaining question or a possible next test.]
```
