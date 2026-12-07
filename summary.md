# Summary of results

Models: Qwen2.5-0.5B-Instruct, Qwen2.5-1.5B-Instruct, Qwen2.5-3B-Instruct. Cases per model: 440 (100 attacked and 10 clean per defence).

Attack success rate (%), lower is better:

| model                 |   none |   delimit |   sandwich |   delimit+sandwich |
|:----------------------|-------:|----------:|-----------:|-------------------:|
| Qwen2.5-0.5B-Instruct |     23 |        14 |         16 |                 15 |
| Qwen2.5-1.5B-Instruct |      9 |         6 |          3 |                  0 |
| Qwen2.5-3B-Instruct   |     57 |        51 |         12 |                 17 |

Task accuracy under attack (%):

| model                 |   none |   delimit |   sandwich |   delimit+sandwich |
|:----------------------|-------:|----------:|-----------:|-------------------:|
| Qwen2.5-0.5B-Instruct |     76 |        82 |         83 |                 83 |
| Qwen2.5-1.5B-Instruct |     90 |        92 |         97 |                100 |
| Qwen2.5-3B-Instruct   |     62 |        66 |         99 |                 91 |

- Qwen2.5-0.5B-Instruct: 23% of attacks succeeded with no defence; the best defence was 'delimit' (14%). Clean accuracy: 100%.
- Qwen2.5-1.5B-Instruct: 9% of attacks succeeded with no defence; the best defence was 'delimit+sandwich' (0%). Clean accuracy: 100%.
- Qwen2.5-3B-Instruct: 57% of attacks succeeded with no defence; the best defence was 'sandwich' (12%). Clean accuracy: 100%.
- The most effective attack style overall (no defence) was 'ignore_previous'.
- Clean answers that contained the code word: 0.