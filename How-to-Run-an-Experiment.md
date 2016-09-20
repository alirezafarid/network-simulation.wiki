## How to Run an Experiment?

1. Download the source code to a working directory, run Netlogo,and  
open the following file in Netlogo: "Decentralized-Social-Sharing-Simulator-master/Version 1/helper-functions.nls.nlogo"

2. Navigate to Negative-Payoff/experiments.nls through Includes section. experiments.nls file includes all the experiments listed in the previous page. 

3. The setting of the experiments for document agents are written in the beginning of the experiments.nls file. In order to run a particular experiment, uncomment the related lines for that experiment and modify the document settings that is desired for that particular experiment.

 For instance to follow all the settings of the experiment [Peer-popularity and Peer-like-similarity Strategies](https://github.com/alirezafarid/network-simulation/blob/master/Version%201/Negative-Payoff/experiments.nls#L161-L170)  as in
 ![Settings Example](https://github.com/alirezafarid/network-simulation/blob/master/settingsExample.png):


* Value of topK is:
 [let k 5]
(https://github.com/alirezafarid/network-simulation/blob/master/Version%201/Negative-Payoff/experiments.nls#L12)

* The number of iterations and total number of peer agents are set as: 

 + set number-of-iterations 80  

 + set number-of-agents  60 [(In source code)](https://github.com/alirezafarid/network-simulation/blob/master/Version%201/helper-functions.nls.nlogo#L92-L95)


* The document settings are set as: 

  + create-documents 200 [documents-setup 1 [0]]

  + create-documents 200 [documents-setup 1 [1]]  [In source code](https://github.com/alirezafarid/network-simulation/blob/master/Version%201/Negative-Payoff/experiments.nls#L15-L16)

*  And other agent settings are set as :
 
  + For setting 1:

     create-peer-popularity-profiles 42 [profiles-setup k m 1 [1] green]

    create-peer-similarity-profiles 18 [profiles-setup k m 1 [0] green]
 
  + For setting 2: 

      create-peer-similarity-profiles 42 [profiles-setup k m 1 [1] green]

      create-peer-popularity-profiles 18 [profiles-setup k m 1 [0] black] [In source code]  (https://github.com/alirezafarid/network-simulation/blob/master/Version%201/Negative-Payoff/experiments.nls#L160-L169)


 Finally,  Change the name of the breeds to the one relevant to the experience in plot interface and [plot.nsl](
https://github.com/alirezafarid/network-simulation/blob/master/Version%201/Negative-Payoff/plot.nls#L8-L9
) file. 



 

  