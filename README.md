# Shun4miMetro-Graphs
> [!NOTE]
> I plan to focus on this project more after this semester is over, and this is mainly for fun. However, since I have other things I need to do, this would not be my main priority. I have already made some progress, but am not ready to publish it to a public repo yet!

Code to find specific graph properties of different metro maps Shun cares about. The code should apply to most other metro systems (or graphs) as well. Also known as Shun4miMetro for short.

<details>
  <summary><b>"How useful is this?"</b></summary>
    <br>
    I will let this part of my GitHub bio speak for itself:
    <br>
    <br>
    <blockquote>
        In terms of CS, I am especially interested in Graph Algorithms, Probabilistic Sketching, Coding Theory, and other cool areas of Theoretical Computer Science. I love coding things that bridge theory with application, often in C++, and a lot of my work centers around algorithmic design rather than visual interfaces.
    </blockquote>
    <br>
    TL;DR Not that useful but it sounds fun and it is very much what Shun would do for fun. It's mainly for algorithmic interest, but has some practical application to real life metro maps.
</details>

## Information about Metro Maps
<details>
  <summary><b>Motivation</b></summary>
  <p>
    <br>
    Shun identifies himself as a 捷運迷 (MRT nerd) as one can see <a href="https://github.com/Taipei-MRT-Scheduler">here</a>, and is mainly only interested in what he considers to be part of the Taipei MRT system (Regular Taipei MRT plus Circular and Sanying Lines from the New Taipei Metro). He is an MRT nerd for many reasons, but one of the main reasons is the aesthetics, connectivity, and "elegance" when considering routing. In other words, it's different graph properties of the metro map, which inspired Shun4miMetro.
    <br>
    <br>
    At first, he planned to do this purely on the Taipei MRT. However, given his dislike for Hong Kong's MTR and especially its routing, he wants to also compare these results with Hong Kong's MTR map. He also has some interest in the Light Rail transit (LRT) system in Hong Kong, and does actually like the trains, but the routing is quite... unique, so that would be considered as well.
    <br>
    <br>
    Above all, Shun4miMetro is an answer to the question: Can graph properties help characterize some intuitive reasons why Shun loves the MRT and dislikes the MTR?
  </p>
</details>
<br>
In this project, "MTR" represents Hong Kong's MTR, "MRT" represents Taipei MRT plus the Circular and Sanying Lines, and "LRT" represents Hong Kong's Light Rail transit system. If in the future, Taipei's LRT were to be added to this project, they would likely be added per line, so it should not cause confusion.

## Graph Properties
This is not an exhaustive list, but simply properties Shun considers interesting to consider, and whose algorithms would likely be implemented. Algorithms would likely be implemented using only C++'s standard library, because ~~Shun loves pain~~ that makes Shun feel like he can enjoy the coding process more. The following results would be compiled into another Markdown document, and would be analyzed. If they help characterize some intuitive reasons why Shun loves the MRT and dislikes the MTR, then they would also be mentioned.

- Minimum dominating set
- Minimum hop dominating set (More detail later)
- Maximum independent set
- Local vertex connectivity
- Local edge connectivity
- Connected components
- Articulation points
- Bridges
- Minimum vertex coloring (chromatic number)
- Treewidth (with optimal tree decomposition and minor-based lower-bound certificates where applicable)

The implementation will primarily target graphs of small treewidth, as is expected for the metro networks considered in this project. For the optimization problems listed above, the goal is to obtain exact optimal solutions on the metro networks considered, rather than necessarily developing algorithms that are efficient on arbitrary graphs.

Some interesting questions (i.e. **rerouting** without consideration for practical operational constraints, while preserving the underlying graph):
- Minimizing the number of train lines
- Maximizing the number of transfer stations among all minimum-line decompositions

And some other more trivial properties:
- Unweighted diameter
- Maximum degree
- Average degree
- Degree distribution
- Clique number
- Cyclomatic number
- Density

Possible future directions:

Stuff related to edge weights, because, for example, in MTR, some stations are 1 min apart (Prince Edward and Mong Kok), but some stations are around 10 mins apart (Kam Sheung Road and Tsuen Wan West). Additionally, if edge weights were to be considered, then vertex weights in transfer stations should also be considered for routing cost.

These results would be very interesting, but they would also feel more like what should be included as a "version 2" (i.e. more practical version) of this project. For now, the project primarily focuses on the combinatorial structure of metro networks rather than actual travel times.

Some properties to consider in version 2 include:
- Weighted diameter
- Minimum spanning tree
- Minimum routing cost tree

## Minor Details
*Stuff about directed graphs/multiedges in LRT and how graphs are going to be stored (adj list or adj mat) later*

*Mixed multigraphs would be considered from the get-go, but talk about which properties this would affect and which not, and which we would consider the underlying undirected graph first*

## What Is a Minimum Hop Dominating Set??
It's related to what I've been doing for research :) For this reason, I may not make the implementation publicly available for now, but I will still share the results for the metro networks considered in this project.

*Include stuff later about what it is*

## Visualization
I plan to make my results visible visualy too, for the MRT, LRT, and MTR. I'm still debating if I want to make them as a C++ GUI or visible on a website, or both if I have time. I know I can use Python, but I'm quite familiar with Python GUI already and want to learn and try something new.

## Code and File Layout
*Insert stuff later*