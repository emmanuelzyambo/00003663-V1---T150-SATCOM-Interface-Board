# KICAD_PROJECT_TEMPLATE :+1:

Please update the repository’s read me, this file,  with a more project specific one 

# Schematic Checks:

Ensure value fields are consistent, not 100nF and 100n, or 2.9k and 2k9, 0.1u and 100n etc, as this will produce separate bom items.
This will become less important as Database takes over but for now, please pay extra attention.

# Export Process:



Once board is complete, validation and data archive steps
1.	Export Step file for fit checks
2.	Request Board review
3.	Implement any changes.
4.	Re-review that all changes have been made.
5.	Create board data pack
    -	Export gerbers
    -	Export drill file
    -	Export Pick and place file
    -	Update step.(please check this file size dose not exceed 100MB as anything over this will be rejected by GitHub when you try to push it to the repository. If it does exceed this limit an there is no obvious way to reduce it then add this file to the git ignore list so it is not committed)
    -	Export BOM
    -	Create stackup document. 
    -	PCB specification 
    -	Zip gerbers as “Gerber_NAME_vx.x.x.zip”
6.	Archive project as “boardNameVx.x.x.zip”

# Ordering Process:
This is a rough guide as there are so many situations  that may alter this 
## R&D Boards
Minor Version updates may skip initial ordering stage but for new boards or significant changes an initial version should be ordered and tested.
To order Initial versions of boards for evaluation 

-	Fill out standard order form for all parts.
-	For PCB enter information into JLCPCB basket, using company account ready for ordering ( if not using JLCPCB for some reason discuss with xxx what is needed for pcb order )
-	Collate costs and request authorization for order.
-	Use orders organiser and point to basket and fill in as needed

## Production Boards
Once board is ready to transition into production 
Collate: 
-	Gerbers
-	Board Specification 
-	Assembly instructions
-	Test Procedure
And email this to production manager for release (Up-issues to assembly instructions and Test procedure not be needed if unchanged)
Coordinate with production manager about supporting initial production units as is appropriate for each project.

# Version naming
- Three-digit version names (V1.2.3); Major release, Feature Changes, Bug fixes
- Major release: Indicates backwards compatibility.
- Feature Changes: Feature improvements that do not affect compatibility with other systems.
- Bug fixes: Bug fixes and disambiguation.  If you think there are files with alterations not carried forward, then the index should be rolled forward.
- Once committed to git add tag to indicate version number if this is the release commit





















