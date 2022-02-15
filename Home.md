Welcome to the VarConLib wiki, for instructions on using the Varying Constants Library.

There's not much here yet, but this resource will be expanded over time.


## Using select_line_pairs.py

This script does most of the work of selecting transitions and then transition pairs from that selection.

- select_line_pairs.py --match-lines -dw 3000 -de 100000
	- Output:
		-  transitions matched between BRASS and Kurucz linelists, "transitions.pkl"
- select_line_pairs.py --pair-lines
	- Reads "transitions.py"
	- Output:
		- pair list, "transition_pairs.pkl"
		- unique transitions within these pairs, "pair_transitions.pkl"
- select_line_pairs.py --query-nist
	- Reads "pair_transitions.pkl"
	- Output:
		- all transitions returned by NIST, "transitions_NIST_returned.pkl"
- select_line_pairs.py --match-nist -dw 3300 --de 100000
	- Reads "transitions_NIST_returned.pkl", "pairs_transitions.pkl"
	- Output:
		- list of transitions matched with NIST, "transitions_NIST_matched.pkl"
- select_line_pairs.py --format-lines
	- Reads "transition_NIST_matched.pkl", "pair_transitions.pkl"
	- Output:
		- matched transitions: "NIST_formatted_transitions.txt"
		- all transitions: "NIST_formatted_transitions_all.txt"
- add blendedness information to manually-edited "NIST_formatted_transitions_with_blends.txt"
- select_line_pairs.py --incorporate-blendedness
	- Reads "NIST_formatted_transitions_with_blends.txt"
	- Output:
		- pairs from NIST-matched transitions with blend information, "transition_pairs.pkl"
- select_line_pairs.py --rate-pairs
	- Reads "transitions_pairs.pkl" (and outputs back to it with blend information)
	- Output:
		- "NIST_formatted_best_transitions.txt"
		- "NIST_formatted_best_pairs.txt"
		- "final_transitions_selection.pkl"
		- "final_pairs_selection.pkl"
- select_line_pairs.py --incorporate-position-information
	- Reads the pkl files above, and rewrites them with a final selection of pairs taking into account their positions on the CCD.