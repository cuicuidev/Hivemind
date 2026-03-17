# Hivemind

A community-driven, collaborative knowledge graph built with Obsidian and Git. 

## About the Project

Hivemind functions as a collective second brain. It is a centralized repository of curated notes, deep-dives, and technical research spanning multiple domains (anything ***you're** experienced at, really). 

The goal is to build an interconnected knowledge base where complex concepts are distilled by domain experts and made accessible to everyone. Instead of relying on isolated personal notes, contributors can build upon and refine existing research, pulling high-quality knowledge directly into their own workflows.

## Why Obsidian and Git?

*   **Decentralized Access:** Because the knowledge base is a standard Git repository containing Markdown files, anyone can clone the graph and integrate it downstream into their personal Obsidian vaults or text editors.
*   **Version-Controlled Quality:** The traditional PR workflow ensures that information is vetted, accurate, and high-quality before being merged into the main graph. Destructive changes or inaccuracies can be easily rolled back by the community.

## Contributing

Hivemind is currently in its initial growth phase. At this stage, we are prioritizing content and graph density over strict contribution guidelines and content validation.

The only rule as of now is **quality**: don't post slop. Contribute notes on subjects you understand deeply. And even then, it's okay to be wrong; what's not okay is to push content mindlessly.

### How to add your knowledge:
1. Fork the repository.
2. Clone your fork locally.
3. Open the folder as a Vault in Obsidian (or not).
4. Add your notes.
    - We will keep the vault flat at first. Directory structure can be figured out later, and it may not even be necessary.
    - Try to link to existing concepts within the vault where applicable, as much as you can. Ideally, we'd want a dense graph.
    - Don't shy away from dangling links, prep them up. Those are our known unknowns, someone might expand on them later.
    - ***¿Can I dump my own vault as is?*** It would probably be best if you didn't. If you're a human being, your vault is likely at least a little messy. Try to extract your highest quality subgraph, and clean it up before submitting. It's best if we don't overdeliver on quantity at first, because early maintainability is hard and the roadmap will become more expensive.
5. Commit your changes and submit a PR.

*It's a standard contribution workflow, really.*

As the graph grows, tagging conventions, linking guidelines, and friction points will be addressed and formalized.

## Roadmap

Right now, the focus is on populating the vault. To maintain graph coherence as the repository scales, we plan to figure out and implement several automated workflows down the line:

*   **Guidelines and conventions (current):** As mentioned above, tagging conventions, linking guidelines, and friction points need to be addressed and formalized.
*   **Automated Link Suggestions:** Implementing GitHub Actions to analyze incoming PRs and suggest relevant backlinks and tags to existing nodes via embedding KNN search, ensuring new notes do not become isolated.
*   **Static Normalization Passes:** Automated formatting checks on incoming PRs to ensure structural consistency across the vault before merging.
*   **Vector Database Integration:** Eventually integrating the finalized static content into a relational database to enable RAG, allowing users and LLMs to semantically query the collective knowledge base.
*   **Expertise Mapping & Intelligent PR Routing:** Utilizing Git history to naturally map out community expertise and automatically assign reviewers to PRs based on their domain knowledge. The Sentience project could also be used for this, as it gets established.