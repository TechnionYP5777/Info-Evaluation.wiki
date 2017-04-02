There have been made projects to communicate with Wikipedia. The ones that support java are:
-	Bliki Engine
-	Deuterium
-	dkpro-jwpl
-	JavaWikiBotFramework
-	Jwiki
-	Kaspar
-	Mediawiki-Japi
-	Wiki.java
-	Wikidata Toolkit
-	WPCleaner

However some of them are irrelevant or don't have the functionality we desire in our project this semester. Here is an overview of the ones that may be relevant.

The most basic one for our needs is the Bliki Engine. It converts wikitext to html. Here is a link to its open source code: [https://bitbucket.org/axelclk/info.bliki.wiki](https://bitbucket.org/axelclk/info.bliki.wiki)

The other suitable engines are: Mediawiki-Japi and Wiki.java
(more on those in a later edit)

## [Mediawiki-Japi](https://github.com/WolfgangFahl/Mediawiki-Japi)
### getting started
In order to add this tool to the project add the dependency below to the pom.xml file:

	<dependency>
	  <groupId>com.bitplan</groupId>
	  <artifactId>mediawiki-japi</artifactId>
	  <version>0.0.17</version>
	</dependency>

### Basic use
	 Mediawiki wiki=new Mediawiki("http://en.wikipedia.org");
on this wiki object we can apply the following functions which may be helpful to our project:

	public String getSectionText(String pageTitle, int sectionNumber)
Wikipedia pages are divided into sections. If we know the number of section we need we can get the string of it by using this function.

	public List<S> getSections(String pageTitle)
There is a Class for sections called S. If we want to get all the sections in the page cause we don't know which one should we use.

	public String getPageHtml(String pageTitle) 

#### The class S
	public String getValue()
This function returns the text of the specific section.

	public String getNumber()
This function returns the number of the specific section.

-------------------------------------------------------------------------------------------------------------

## [Wiki-Java](https://github.com/MER-C/wiki-java)

### getting started
In order to add this tool to the project add the dependency below to the pom.xml file:

	 <dependency
	     <groupId>org.wikipedia</groupId>
	     <artifactId>wiki-java</artifactId>
	     <version>0.32-SNAPSHOT</version> 
	     <modelVersion>4.0.0</modelVersion>
	 </dependency>

## useful methods:

###The Enum Wiki.Gender
	 valueOf(java.lang.String name)
Returns the enum constant of this type with the specified name. 

	 values()
Returns an array containing the constants of this enum type, in the order they are declared.

## class org.wikipedia.ParserUtils

	 static java.lang.String	formatList(java.lang.String[] pages)
Formats a list of pages, say, generated from one of the query methods into something that would be editor-friendly.

	 static java.lang.String	linksearchResultsToHTML(java.util.List[] results, Wiki wiki, java.lang.String domain)
Renders output of Wiki.linksearch(java.lang.String) in HTML.

	 static java.lang.String	linksearchResultsToWikitext(java.util.List[] results, java.lang.String domain)
Renders output of Wiki.linksearch(java.lang.String) in wikitext.

	 static java.lang.String[]	parseList(java.lang.String list)
Parses a list of links into its individual elements.

	 static java.lang.String	recode(java.lang.String in)
Reverse of Wiki.decode()

	 static java.lang.String	revisionsToHTML(Wiki wiki, Wiki.Revision[] revisions)
Generates HTML from Wiki.Revisions.

	 static java.lang.String	revisionsToWikitext(Wiki wiki, Wiki.Revision[] revisions)
Turns a list of revisions into human-readable wikitext. 

## class org.wikiutils.ParseUtils

	 static java.lang.String	parseFromPageRegex(java.lang.String text, java.lang.String regex)
Parses out the first group of matching text, based on specified regex.

	 static java.lang.String	parseTemplateFromPage(java.lang.String text, java.lang.String template, boolean redirects, Wiki wiki)
Parses out the first instance of a template from a body of text, based on specified template.

## class org.wikipedia.servlets.XWikiLinksearch

fields:
static Wiki[]	importantwikis 
static Wiki[]	top20wikis 
static Wiki[]	top40wikis 

methods:

	 void	doGet(javax.servlet.http.HttpServletRequest request, javax.servlet.http.HttpServletResponse response)
This servlet is intended to run on Google App Engine, see { @link https://cloud.google.com/appengine/docs/quotas here } and { @link https://cloud.google.com/appengine/docs/java#Java_The_sandbox here } for what you can and cannot do in this environment.

	 static void	linksearch(java.lang.String domain, java.lang.StringBuilder buffer, Wiki[] wikis, boolean https, boolean mailto, int... ns) 

	 static void	main(java.lang.String[] args)
Main for testing/offline stuff.