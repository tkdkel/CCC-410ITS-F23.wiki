# Deliverable Statement
Our design project was centered around trying to get everything planned and the feasibility of setting up a PXE server in the Esports Facility at Lakeside. We used this time to set up meetings with associated parties, look into management software, create proposals, and research how to set up the PXE server. There were a few things that couldn't get done due to conflicting schedules, but those should be finished within a week of posting this.

# Objectives
- [ ] Meet with Christian Konczal to discuss what he wants for the facility and the budget
- [ ] Create a one-page proposal for the project to give to Central ITS
- [ ] Meet with Chris North of Central ITS to see if we're allowed to install a PXE server at Lakeside and the protocols that need to be followed
  - [ ] Assess network topology
- [ ] Gather information on the PCs (OS, required applications, etc.)
- [ ] Research types of physical servers that could be used and programs that could be used to manage the PCs

# References and Project Board
* [Project Board](https://github.com/users/tkdkel/projects/2)
* [Added References](https://github.com/tkdkel/CCC-410ITS-03/wiki/References#added-references-as-of-10823)

# Completed Tasks
> The following is detailed documentation for the objectives we finished during this first Design Project. 

### Meeting with Christian
We met with Christian Konczal to discuss what he wants for the Esports Facility. The basic idea is that all of the computers could be booted off of one image, allowing for easy updates and patches as well as management. He also wants it set up so that any customized settings (like mouse acceleration, pointer speed, display, etc.) can be undone whenever the PCs reboot. This would prevent people from having to reset everything to default settings right before a match, which is crucial for timeliness and playability. It would also be set to uninstall any non-whitelisted programs on reboot, which can help facility managers since they wouldn't have to go uninstall games at the end of their shift. 

During the meeting, we also looked into programs for managing the server and PCs. Christian worked at a school that used a PXE server for their esports facility, so he was able to give input on what we should be looking for. One of the programs that would be good for us is GGLeap, but it's too expensive. Metactix would be a good contender for this, but we have to contact the company to look at pricing. We're planning on doing that once we get the project approved by Chris North and have actually purchased the physical server. 

### Meeting with Chris North
This objective isn't finished, but we are working on it. 