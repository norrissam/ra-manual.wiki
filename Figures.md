#### Figure style
The background should always be white 
```
graphregion(color(white))
```
Here are some good colors for lines and markers:
```
red-pink: 216 27 96
blue: 30 136 229
green: 68 128 63
orange: 255 193 7
other stata ones: midblue, cranberry
```
Graphs should be legible in black and white:
- For scatter plots, use different marker shapes to differentiate groups (circle, triangle, square, etc.)
- Use longdash and dash to differentiate lines



#### Multiple panel figure 
Titles and notes should not be on the graph. We add them using a tex wrapper. 
Here is an example of a figure with multiple panels:
```
\clearpage
    \begin{figure}[!ht]
    \centering
    \caption{Effect of police response on future calls}
    \label{fig:future_calls}
    \begin{tabular}{c}
     (a) Effect on future call within 30 days \\
    \includegraphics[width=0.75\textwidth]{fig/future_calls/effect_30_days.pdf} \\
     (b) Effect on future call within 60 days \\ 
    \includegraphics[width=0.75\textwidth]{fig/future_calls/effect_60_days.pdf} \\
    \end{tabular}
    \parbox{\textwidth}{\footnotesize
    \vspace{1eX}\emph{Notes}: ...
    }
\end{figure}
```