**Create an organization**  
e.g. The Plant List  
Note: name, id, and contact email are required fields.  ID can be anything you want it to be e.g. “TPL”  

**Create a resource linked to that org**

From the organization page click on “Create a new resource”

_Add: Resource Name, URL and Type_

Example,  
*  Resource Name = Harvest The Plant List
* URL= https://github.com/worldflora/tpl/archive/master.zip
* Type=DwC_Archive

Drop down options for Type are :  
DwC_Archive, IDENTIFICATION_KEY, PHYLOGENTIC_TREE, GBIF, IUCN

Note:  url should point to a web accessible version of the resource

_Add parameters to the resource_

Enter parameter name e.g. taxon.processing.mode  Then click “add parameter”.  Once parameter shows up add the value for the parameter e.g. IMPORT_TAXA_BY_AUTHORITY

Note:  parameter names are all lowercase terms separated by periods and parameter values are all UPPERCASE TERMS separated by underscores

List of parameter options  
_taxon.processing.mode_  
* IMPORT_TAXA_BY_AUTHORITY – use when you are uploading a taxonomic backbone file that other content files will be matched to.  
* IMPORT_TAXA
* CHECK_TAXA

_reference.processing.mode_

* SKIP_REFERENCES – use when there are no references in the DWC Archive
* IMPORT_REFERENCES_DONT_DELETE_GLOBAL  
* IMPORT_REFERENCES

_vernacularName.processing.mode_

* SKIP_VERNACULAR_NAME – use if you want to only upload the scientific names and ignore the common names  
* IMPORT_VERNACULAR_NAME – use if you want to upload the common names 

_family_  
* Type in any relevant family names – e.g. Asparagaceae (family parameter is optional but supposedly makes it run faster)

_image.processing.mode_  
* IMPORT_IMAGES

_Other available parameters:_  (Note:  I was unable to verify what these parameters did from the Kew folks)
* CHECK_TAXA  
* IMPORT_DESCRIPTIONS  
* IMPORT_DESCRIPTIONS_DONT_DELETE_GLOBAL  
* IMPORT_DISTRIBUTION  
* IMPORT_DISTRIBUTION_DONT_DELETE_GLOBAL  
* IMPORT_IDENTIFIERS  
* IMPORT_IDENTIFIERS_DONT_DELETE_GLOBAL  
* IMPORT_IMAGES  
* IMPORT_IMAGES_DONT_DELETE_GLOBAL  
* IMPORT_KEYS  
* IMPORT_KEYS_DONT_DELETE_GLOBAL  
* IMPORT_MEASUREMENT_OR_FACT  
* IMPORT_MEASUREMENT_OR_FACT_DONT_DELETE_GLOBAL  
* IMPORT_PHYLOGENIES  
* IMPORT_PHYLOGENIES_DONT_DELETE_GLOBAL  
* IMPORT_REFERENCES  
* IMPORT_REFERENCES_DONT_DELETE_GLOBAL  
* IMPORT_TAXA  
* IMPORT_TAXA_BY_AUTHORITY  
* IMPORT_TERMS  
* IMPORT_TERMS_DONT_DELETE_GLOBAL   
* IMPORT_TYPE_AND_SPECIMEN  
* IMPORT_TYPE_AND_SPECIMEN_DONT_DELETE_GLOBAL  
* IMPORT_VERNACULAR_NAME  
* IMPORT_VERNACULAR_NAME_DONT_DELETE_GLOBAL  
* NOT_MODIFIED  
* SKIP_DESCRIPTIONS  
* SKIP_DISTRIBUTION  
* SKIP_IDENTIFIERS  
* SKIP_IMAGES  
* SKIP_KEYS  
* SKIP_MEASUREMENT_OR_FACT  
* SKIP_PHYLOGENIES  
* SKIP_REFERENCES  
* SKIP_TAXA  
* SKIP_TERMS  
* SKIP_TYPE_AND_SPECIMEN  
* SKIP_VERNACULAR_NAME  
* SKIP_WITH_ERROR

**Place Content files in a public location for harvesting**  

Note:  Currently These files have to be located in a http environment and not https because eMonocot cannot unpack the zip files in https.  Code changes will need to be made to allow for files in https locations such as Dropbox, Google Drive.  


**Run Harvester**  

To begin the harvest, click on the Resource page and choose the “Harvest” button at the top of the page  

**To monitor progress of the upload**   

Progress is visible on the resource page as the numbers at the bottom increase e.g.  http://demo.worldfloraonline.org/resource/32769, or by following the "Harvester Link" from the resource page (requires a username and password - admin/letmein) which shows progress of each step.

**In case of errors**  

The most detailed information is available in /var/log/tomcat7/world-flora-harvest.log
the second place is the import job definition: https://github.com/RBGKew/eMonocot/blob/master/emonocot-harvest/src/main/resources/META-INF/spring/batch/jobs/darwinCoreArchiveHarvesting.xml  

**If harvest stalls and you can’t quit the job**  

Go to the resource page, and choose "Edit this resource".  Delete "STARTED" from the "Status" field, and save the resource.  The "Harvest" button will then be reactivated.  

**Reharvesting**  

 "Harvest Changes" checks if the file has been modified, according to the web server, and doesn't bother to reharvest if it hasn't.  

**How values are mapped from resource file to the user interface in eMonocot**  

_Rights_  

eMonocot is looking for rights info in meta.xml file

``<field index="28" term="http://purl.org/dc/terms/rights" default="See <a href="http://kew.org/about-kew/website-information/legal-notices/index.htm">http://kew.org/about-kew/website-information/legal-notices/index.htm</a> You may use data on these Terms and Conditions and on further condition that: The data is not used for commercial purposes; You may copy and retain data solely for scholarly, educational or research purposes; You may not publish our data, except for small extracts provided for illustrative purposes and duly acknowledged; You acknowledge the source of the data by the words "With the permission of the Trustees of the Royal Botanic Gardens, Kew" in a position which is reasonably prominent in view of your use of the data; Any other use of data or any other content from this website may only be made with our prior written agreement."/> ``  

If the harvestor does not recognize any rights information in the meta.xml or eml files it inserts a default value “All Rights Reserved”    

_taxonRank_  

values in this field will show up in a search results page under Rank.  Terms in the contributor’s file must match those in the controlled vocabulary.  For a list of terms see below
  

    DOMAIN("dom."),
    KINGDOM("king."),
    SUBKINGDOM("subking."),
    SUPERPHYLUM("superphyl."),
    PHYLUM("phyl."),
    SUBPHYLUM("subphyl."),
    SUPERCLASS("supercl."),
    CLASS("cl."),
    SUBCLASS("subcl."),
    SUPERORDER("superord."),
    ORDER("ord."),
    SUBORDER("subord."),
    INFRAORDER(null),
    SUPERFAMILY("superfam."),
    FAMILY("fam."),
    SUBFAMILY("subfam."),
    TRIBE("trib."),
    SUBTRIBE("subtrib."),
    /**
     * Used for any other unspecific rank above genera.
     */
    SUPRAGENERIC_NAME("supergen."),
    GENUS("gen."),
    SUBGENUS("subgen."),
    SECTION("sect."),
    SUBSECTION("subsect."),
    SERIES("ser."),
    SUBSERIES("subser."),
    /**
     * used for any other unspecific rank below genera and above species.
     */
    INFRAGENERIC_NAME("infragen."),
    SPECIES("sp."),
    /**
     * used for any other unspecific rank below genera and above species.
     */
    INFRASPECIFIC_NAME("agg."),
    SUBSPECIES("subsp."),
    /**
     * used also for any other unspecific rank below subspecies.
     */
    INFRASUBSPECIFIC_NAME("infrasubsp."),
    VARIETY("var."),
    SUBVARIETY("subvar."),

    FORM("f."),
    SUBFORM("subf."),

    /**
     * Microbial rank based on pathogenic reactions in one or more hosts.
     * For recommendations on designating pathovars and use of designations when reviving names see
     * Dye et al. (1980) Standards for naming pathovars of phytopathogenic bacteria and a list of pathovar names and pathotype strains.
     * Rev. Plant Pathol. 59:153–168.
     * See <a href="http://www.ncbi.nlm.nih.gov/books/NBK8812/table/A844/?report=objectonly">Bacteriological Code</a>
     * See <a href="http://www.isppweb.org/about_tppb_naming.asp">International Standards for Naming Pathovars of Phytopathogenic Bacteria</a>
     * See <a href="http://sipav.org/main/jpp/index.php/jpp/article/view/682">Demystifying the nomenclature of bacterial plant pathogens</a>
     * See <a href="http://link.springer.com/chapter/10.1007/978-94-009-3555-6_171">Problems with the Pathovar Concept</a>
     *
     * For example Pseudomonas syringae pv. lachrymans
     */
    PATHOVAR("pv."),

    /**
     * Microbial rank based on biochemical or physiological properties.
     * See <a href="http://www.ncbi.nlm.nih.gov/books/NBK8812/table/A844/?report=objectonly">Bacteriological Code</a>
     *
     * For example Francisella tularensis biovar tularensis
     */
    BIOVAR("biovar"),

    /**
     * Microbial rank based on production or amount of production of a particular chemical.
     * See <a href="http://www.ncbi.nlm.nih.gov/books/NBK8812/table/A844/?report=objectonly">Bacteriological Code</a>
     *
     * For example Vibrio alginolyticus chemovar iophagus
     */
    CHEMOVAR("chemovar"),

    /**
     * Microbial rank based on morphological characterislics.
     * See <a href="http://www.ncbi.nlm.nih.gov/books/NBK8812/table/A844/?report=objectonly">Bacteriological Code</a>
     *
     * For example Acinetobacter junii morphovar I
     */
    MORPHOVAR("morphovar"),

    /**
     * Microbial infrasubspecific rank based on reactions to bacteriophage.
     * See <a href="http://www.ncbi.nlm.nih.gov/books/NBK8812/table/A844/?report=objectonly">Bacteriological Code</a>
     *
     * For example Staphyloccocus aureus phagovar 42D
     */
    PHAGOVAR("phagovar"),

    /**
     * Microbial infrasubspecific rank based on antigenic characteristics.
     * See <a href="http://www.ncbi.nlm.nih.gov/books/NBK8812/table/A844/?report=objectonly">Bacteriological Code</a>
     *
     * For example Salmonella enterica serovar Dublin
     */
    SEROVAR("serovar"),

    /**
     * Microbial infrasubspecific rank based on chemical constitution.
     * See <a href="http://www.ncbi.nlm.nih.gov/books/NBK8812/table/A844/?report=objectonly">Bacteriological Code</a>
     *
     * For example Thymus vulgaris ct. geraniol
     */
    CHEMOFORM("chemoform"),

    /**
     * Microbial infrasubspecific rank.
     * A parasitic, symbiotic, or commensal microorganism distinguished primarily by adaptation to a particular host or habitat.
     * Named preferably by the scientific name of the host in the genitive.
     * See <a href="http://www.ncbi.nlm.nih.gov/books/NBK8812/table/A844/?report=objectonly">Bacteriological Code</a>
     *
     * For example Puccinia graminis f. sp. avenae
     */
    FORMA_SPECIALIS("f.sp."),

    CULTIVAR_GROUP,
    CULTIVAR("cv."),

    /**
     * A microbial strain.
     */
    STRAIN("strain"),