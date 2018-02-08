# Users

User Ids must run from 2000 to 2999.
This user id must apply for any system located not only in ixtlilton but in the UIBCDF.

| Name    |   Id | Description                                                    |
| ---     |  --- | ---                                                            |
| UIBCDF  | 1000 | Generic lab username to run admind tasks, tests and benchmarks |
| liliana | 2000 | Liliana                                                        |
| diego   | 2001 | Diego                                                          |
| homero  | 2002 | Homero                                                          |

## UIBCDF User

The user belongs to the groups: wheel, projects and archive.

## New User

### Internal

A new user from the UIBCDF has to update the groups he/she belongs to: projects 

'''
usermod -aG projects username
'''

### With lab rights

A new user from the UIBCDF with sudo rights should belong to the groups: wheel, projects and archive.

'''
usermod -aG projects username
usermod -aG archive username
'''

### External

A new external user does not belong to the group "projects" but to specific projects group defined ad hoc.

# Groups

Group Ids must run from 3000 to 3999.


| Name     | Id                   | Description                                                                                                       |
| ---      | ---                  | ---                                                                                                               |
| projects | 3000                 | Any project located in /Data/projects without specific groupid                                                    |
| projectA | 3000 + i (i=1,..499) | project A in /Data/projects with specific rights (e.g.: belonging to external user without access to any project) |
| archive  | 3500                 | Any project already stored in /ColdStorageRoom/archive                                                            |

