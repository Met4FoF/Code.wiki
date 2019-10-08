# Introduction

On [git-scm.com](https://git-scm.com/) a complete Git glossary is provided. We quote this website but list only the meaning of the most important terms. Visit [git-scm.com/docs/gitglossary](https://git-scm.com/docs/gitglossary) to get the full list. Some more or solely GitHub related descriptions are taken from [help.github.com/articles/github-glossary](https://help.github.com/articles/github-glossary/).

A good overview of the Git Client-Host communication commands is given by [Oliver Steele](https://blog.osteele.com/) in this image:

![Git communication commands](https://images.osteele.com/2008/git-transport.png)

and for a general Git workflow in this image:

![Possible Git workflow](https://images.osteele.com/2008/git-workflow.png)

# Glossary

*   ### bare repository

    A bare repository is normally an appropriately named directory with a `.git` suffix that does not have a locally [checked-out](#checkout) copy of any of the files under revision control. That is, all of the Git administrative and control files that would normally be present in the hidden `.git` sub-directory are directly present in the `repository.git` directory instead, and no other files are present and checked out. Usually publishers of public repositories make bare repositories available.

*   ### branch

    A "branch" is an active line of development. The most recent [commit](#commit) on a branch is referred to as the tip of that branch. The tip of the branch is referenced by a branch [head](#head), which moves forward as additional development is done on the branch. A single Git [repository](#repository) can track an arbitrary number of branches, but your [working tree](#working-tree) is associated with just one of them (the "current" or "checked out" branch), and [HEAD](#head-1) points to that branch.

*   ### checkout

    The action of updating all or part of the [working tree](#working-tree) ... from the [object](#object) database, and updating the [index](#index) and [HEAD](#head-1) if the whole [working tree](#working-tree) has been pointed at a new [branch](#branch).

*   ### clean

    A [working tree](#working-tree) is clean, if it corresponds to the [commit](#commit) referenced by the current [head](#head). ...

*   ### clone

    A clone is a copy of a [repository](#repository) that lives on your computer instead of on a website's server somewhere, or the act of making that copy. With your clone you can edit the files in your preferred editor and use Git to keep track of your changes without having to be online. It is, however, connected to the remote version so that changes can be synced between the two. You can [push](#push) your local changes to the [remote](#remote-repository) to keep them synced when you're online.

*   ### collaborator

    A collaborator is a person with read and write access to a [repository](#repository) who has been invited to [contribute](#contributor) by the repository owner.

*   ### commit

    As a noun: A single point in the [Git](#git) history; the entire history of a project is represented as a set of interrelated commits. The word "commit" is often used by Git in the same places other revision control systems use the words "revision" or "version". ...

    As a verb: The action of storing a new snapshot of the project’s state in the Git history, by creating a new commit representing the current state of the [index](#index) and advancing [HEAD](#head-1) to point at the new commit.

*   ### contributor

    A contributor is someone who has contributed to a project by having a [pull request](#pull-request) [merged](#merge) but does not have [collaborator](#collaborator) access.

*   ### detached HEAD

    Normally the [HEAD](#head-1) stores the name of a [branch](#branch), and commands that operate on the history ... leading to the tip of the branch the HEAD points at. However, [Git](#git) also allows you to [check out](#checkout) an arbitrary [commit](#commit) that isn’t necessarily the tip of any particular branch. The HEAD in such a state is called "detached".

    Note that commands that operate on the history of the current branch (e.g. `git commit` to build a new history on top of it) still work while the HEAD is detached. They update the HEAD to point at the tip of the updated history without affecting any branch. Commands that update or inquire information about the current branch (e.g. `git branch --set-upstream-to` that sets what [remote-tracking branch](#remote-tracking-branch) the current branch integrates with) obviously do not work, as there is no (real) current branch to ask about in this state.

*   ### diff

    A diff is the difference in changes between two [commits](#commit), or saved changes. The diff will visually describe what was added or removed from a file since its last commit.

*   ### dirty

    A [working tree](#working-tree) is said to be "dirty" if it contains modifications which have not been [committed](#commit) to the current [branch](#branch).

*   ### fetch

    Fetching a [branch](#branch) means to get the branch’s [head](#head) from a [remote repository](#remote-repository), to find out which objects are missing from the local [object](#object) database, and to get them, too. See also [git-fetch[1]](https://git-scm.com/docs/git-fetch).

*   ### fork

    A fork is a personal copy of another (N.B.: GitHub) user's [repository](#repository) that lives on your (N.B.: GitHub) account. Forks allow you to freely make changes to a project without affecting the original. Forks remain attached to the original, allowing you to submit a [pull request](#pull-request) to the original's author to update with your changes. You can also keep your fork up to date by [pulling](#pull) in updates from the original.

*   ### Git

    Git is an open source program for tracking changes in text files, and is the core technology that GitHub, the social and user interface, is built on top of.

*   ### head

    A named reference to the [commit](#commit) at the tip of a [branch](#branch). Heads are stored in a file in `$GIT_DIR/refs/heads/` directory ... .

*   ### HEAD

    The current [branch](#branch). In more detail: Your [working tree](#working-tree) is normally derived from the state of the tree referred to by HEAD. HEAD is a reference to one of the [heads](#head) in your repository, except when using a [detached HEAD](#detached-head), in which case it directly references an arbitrary [commit](#commit).

*   ### index

    A collection of files with stat information, whose contents are stored as [objects](#object). The index is a stored version of your [working tree](#working-tree). Truth be told, it can also contain a second, and even a third version of a working tree, which are used when [merging](#merge).

*   ### issue

    Issues are suggested improvements, tasks or questions related to the [repository](#repository). Issues can be created by anyone (for public repositories), and are moderated by repository [collaborators](#collaborator). Each issue contains its own discussion forum, can be labelled and assigned to a (N.B.: GitHub) user.

*   ### master

    The default development [branch](#branch). Whenever you create a [Git](#git) [repository](#repository), a branch named "master" is created, and becomes the active branch. In most cases, this contains the local development, though that is purely by convention and is not required.

*   ### merge

    As a verb: To bring the contents of another [branch](#branch) (possibly from an external [repository](#repository)) into the current branch. In the case where the merged-in branch is from a different repository, this is done by first [fetching](#fetch) the [remote](#remote-repository) branch and then merging the result into the current branch. This combination of fetch and merge operations is called a [pull](#pull). Merging is performed by an automatic process that identifies changes made since the branches diverged, and then applies all those changes together. In cases where changes conflict, manual intervention may be required to complete the merge.

    As a noun: ... a successful merge results in the creation of a new [commit](#commit) representing the result of the merge, and having as [parents](#parent) the tips of the merged branches. This commit is referred to as a "merge commit", or sometimes just a "merge".

*   ### object

    The unit of storage in [Git](#git). It is uniquely identified by the [SHA-1](#sha-1) of its contents. Consequently, an object can not be changed.

*   ### origin

    The default upstream [repository](#repository). Most projects have at least one upstream project which they track. By default origin is used for that purpose. New upstream updates will be [fetched](#fetch) into [remote-tracking branches](#remote-tracking-branch) named *origin/name-of-upstream-branch*, which you can see using `git branch -r`.

*   ### parent

    A [commit](#commit) [object](#object) contains a (possibly empty) list of the logical predecessor(s) in the line of development, i.e. its parents.

*   ### pull

    Pulling a [branch](#branch) means to [fetch](#fetch) it and [merge](#merge) it. See also [git-pull[1]](https://git-scm.com/docs/git-pull).

*   ### pull request

     Pull requests are proposed changes to a [repository](#repository) submitted by a (N.B.: GitHub) user and accepted or rejected by a repository's [collaborators](#collaborator). Like [issues](#issue), pull requests each have their own discussion forum. For more information, see "[About pull requests](https://help.github.com/articles/about-pull-requests/)."

*   ### push

    Pushing a [branch](#branch) means to get the branch’s [head](#head) ref from a [remote repository](#remote-repository), find out if it is an ancestor to the branch’s local head ref, and in that case, putting all [objects](#object), which are reachable from the local head ref, and which are missing from the remote repository, into the remote object database, and updating the remote head ref. If the remote head is not an ancestor to the local head, the push fails.

*   ### remote repository

      A [repository](#repository) which is used to track the same project but resides somewhere else. To communicate with remotes, see [fetch](#fetch) or [push](#push).

*   ### remote-tracking branch

    A ref that is used to follow changes from another [repository](#repository). It typically looks like *refs/remotes/foo/bar* (indicating that it tracks a branch named *bar* in a remote named *foo*) ... . A remote-tracking branch should not contain direct modifications or have local [commits](#commit) made to it.

*   ### repository

    A collection of refs together with an [object](#object) database ... .

*   ### SCM

    Source code management (tool).

*   ### SHA-1

    "Secure Hash Algorithm 1"; a cryptographic hash function. In the context of [Git](#git) used as a synonym for [object](#object) name.

*   ### stash entry

    An [object](#object) used to temporarily store the contents of a [dirty](#dirty) working directory and the index for future reuse.

*   ### submodule

    A [repository](#repository) that holds the history of a separate project inside another repository (the latter of which is called [superproject](#superproject)).

*   ### superproject

    A [repository](#repository) that references repositories of other projects in its [working tree](#working-tree) as [submodules](#submodule). The superproject knows about the names of (but does not hold copies of) [commit](#commit) [objects](#object) of the contained submodules.

*   ### working tree

    The tree of actual checked out files. The working tree normally contains the contents of the [HEAD](#head-1) [commit](#commit)’s tree, plus any local changes that you have made but not yet committed.
