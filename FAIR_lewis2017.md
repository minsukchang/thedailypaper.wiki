[Link to Paper (PDF)]( https://s3.amazonaws.com/end-to-end-negotiator/end-to-end-negotiator.pdf )

[Link to Blog](https://code.facebook.com/posts/1686672014972296/deal-or-no-deal-training-ai-bots-to-negotiate/)

facebook advertised this work as a “negotiating chatbot” in the media, but more relevant contribution for us I think is “dialogue rollout” where they simulate possible future dialogue paths. Their code and dataset is available online. It’s actually a fun ML paper to read, because it’s not another “we did deep learning with this and it works well” paper

Dialogues collected on AMT

| Metric                	| Dataset 	|
|-----------------------	|---------	|
| #of dialogues         	| 5808    	|
| avg turn per dialogue 	| 6.6     	|
| avg words per turn    	| 7.6     	|
| % agreed              	| 80.1    	|
| avg score ( /10)      	| 6.0     	|
| % pareto optimal      	| 76.9    	|

Tested on 4 methods vs Likelihood & vs Human
* Likelihood
* RL
* Rollout
* RL + Rollout

RL+Rollout performs best vs Likelihood, but vs Human it varies