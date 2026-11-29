# Day-01
We are going to Gemini Enterprise agent platform

what is the difference between prototype agent and enterprise agent.
Prototype agent: (Day 1 operations)
IN prototype
you can provide a coding agent with a prompt and ask it to create a k8s troubleshooting agent , probably provide it access to k8s logs and in no time we can have a k8s agent ready.
SO you can ask agent what is the issue with my k8s cluster, it looks at the cluster and gives back response.
At this point in time, we have working prototype basically Day 1 operations 
![alt text](image.png)

But the real challange is taking this prototype and deploy it at production level.
But the actaul questions are like below: (things that seperate a prototype to an actaul agent and basically Day 2 operations)
![alt text](image-1.png)


Protype agent:
![alt text](image-2.png)

So we are going to use features provided by google gemini Enterprise agent platform: (Enterprise Agent Features)
1. Agent Evaluation :
evaluating the agent response against the proper response

2. Agent Runtime :
 where will you run the agent -> Lets say we have protype working locally but to make it available to end users , you want to deploy and scale it. like users, incidents, scaling...

3. Memory Bank :
Lets say there is some issue last week about sudden spike, so if the same issue happens again now, the agent instead of performing again, it would be better if it has memory of previous solution , so in that case we use memory bank.
 so memory bank provides persistent memory for the agents allowing them to maintain context beyond a single interaction or a single session.basically mantain historical context to investige future agents.

4. Agent Identity + SPIFFE :
Help to find identity of the agent, let say we have 2 agents one is for read the k8s logs (read access), other agent is maintaing the infra (needs read + write access), so there should be someone who maintains all the identity and all...

5.  Google cloud's Observability and cost (Observability + Cost) : 
Used to check what did agent perform , what activities did it perform.
you want constantly monitor the cost like checking which model the agent is using and all...so that we can track the agent.

6. Model Garden: To use differnt models as per our case like effiency , cost and performance.

In this service we can get to learn all the above features provided by google cloud enterprise agent platform., by building a real time k8s investigation agent.

