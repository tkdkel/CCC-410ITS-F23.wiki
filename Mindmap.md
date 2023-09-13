![image](https://github.com/tkdkel/CCC-410ITS-03/assets/71239751/2c66d226-8cfe-4045-95e2-f7c308581bc1)

> To interact with the mindmap, click this [link](https://drive.google.com/file/d/1rDBu1rnzsldlV8dDPoZIj0qf9xSGlwuw/view?usp=sharing) and open the document using MindMup2.

# PXE Server Outline

## Requirement Gathering
### PC Specifications
### Game and Software Catalog
> We already have a list of whitelisted programs and games that should be on the PCs by default.
### Network Infrastructure Assessment
> Current network topology and bandwitdth need to be looked at to ensure they can support the PXE boot process.

## Design
### PXE Server Configuration
> Appropriate hardware and software should be selected. Needs to be set up with the capacity and performance capabilities that are required for the facility. This will probably be difficult since we haven't worked with PXE servers before.
### Network Design
> VLANs could help with handling the PXE boot request, but may not be possible.
### OS Image Creation
> Since facility managers need to be able to monitor computers and the people using them, certain requirements will be needed on the OS image.
### Backup and Recovery Plan

## Implementation
### PXE Server Setup
### DHCP and TFTP Configuration
> The network doesn't belong to us, so we will need to be cautious about configuring things like this.
### System Rollout

## Integration
### Profile Management
> Currently have to sign people into the Esports Facility by swiping their IDs and everyone is using a default account. Could design a system where individual players can have profiles that save game settings and key binds based on ID number.
### Analytics and Monitoring
> Integrate tools that can monitor system performance, usage patterns, and potential bottlenecks.

## Testing
### Functionality
> Testing to ensure all PCs can boot from PXE server without issues
### Performance
> Have players test the system's performance load via a PUG (pick-up-game) or something of that nature.
### Security
> Evaluate the security of the PXE setup to prevent unauthorized access and potential attacks.

## Document and Training
### GitHub Documentation
> Create GitHub documentation on a CCE account that can be accessed in the future and can be updated by anyone who has the user and password.
### Initial training
> Have a few training sessions with the facility managers and Director of Esports to explain how the PXE server works and familiarize them with it.

## Scalability
### Updates
### Ability to Expand
> The Esports Facility will probably end up getting more PCs in the future. We need to create the PXE server with that in mind.