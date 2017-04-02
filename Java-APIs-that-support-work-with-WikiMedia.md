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
