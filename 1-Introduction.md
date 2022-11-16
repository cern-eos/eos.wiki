`EOS Open Storage combines and re-enacts concepts of filesystem, archive and cloud storage.`

The EOS storage system was created for the extreme computing requirements at the Large Hardon Collider (LHC) at CERN. EOS stands for EOS Open Storage and started as a disk-only storage system developed since 2010 at CERN. EOS is deployed as storage service at CERN and in dozens of other installations in the Worldwide LHC Computing GRID community (WLCG), at the Joint Research Centre of the European Commission (JRC [3]) and the Australian Academic and Research Network (AARNet).

<img width="1190" alt="Screenshot 2022-11-16 at 18 57 44" src="https://user-images.githubusercontent.com/2655845/202257356-92592b11-1c81-4837-880b-c151e56795e2.png">

### EOS Open Storage at CERN
EOS instances at CERN store more than seven billion files and provide 700 petabytes of disk storage capacity using over 60k hard drives (as of June 2022), matching the exceptional performance of the LHC machine and experiments. 

<img width="400" alt="Screenshot 2022-11-16 at 16 51 01" src="https://user-images.githubusercontent.com/2655845/202228277-ca7266ab-7389-4a2b-98be-5e26700711be.png">

Over 12k scientists of 110 nationalities, from institutes in more than 70 countries have access to data stored in EOS using remote access protocols and a mounted filesystem interface. EOS represents the foundation of many services at CERN. 

### CTA - Tape Storage
The CERN Tape Archive CTA uses EOS as the user facing disk storage system which connects to the tape infrastructure and additional tape services. The integrated data stored on tape will exceed 1 exabyte during 2023. 

### CERNBox - Sync & Share
A second CERN service leveraging EOS functionality is CERNBox [6]. CERNBox provides Sync&Share functionality offering at least 1 terabyte of personal space to users or projects. Other features include a web portal, sync clients for most common platforms and reliance on the open-source ownCloud file hosting suite.

### Driving Development
EOS development has been driven over the last decade by requirements coming from the above use cases and a very diverse user community. Several features and functionalities of EOS are provided in neither conventional POSIX oriented nor cloud storage systems. 

