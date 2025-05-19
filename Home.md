Did you get bored? Last couple of days I faced an error in a project. The goal was to process a PDF in Spring Boot and analyze it through the GEMINI-AI model. Everything worked fine and we got the expected output. However, we encountered an issue with one file which was an image-scanned PDF from around 1969, likely written in typewriter format.
In the actual scenario, when we uploaded this PDF and tried to process it, we got a Runtime Exception with response code 500. The console in IntelliJ IDEA showed: java.lang.RuntimeException: com.fasterxml.jackson.core.exc.StreamConstraintsException: String value length (20054016) exceeds the maximum allowed (20000000, from StreamReadConstraints.getMaxStringLength())
At first, I searched for the issue on Google and found some similar issues but not the exact one. In a GitHub repository, there were some conversations between developers and some code with ObjectMapper, but that couldn't resolve the issue. I also went back and forth with the problem on different AI platforms and still couldn't resolve it.
After extensive searching, I finally found a solution that worked and resolved the issue. The process was to override the default Jackson character limit. Then it worked fine:


@Configuration
public class JacksonConfig {
    static {
           StreamReadConstraints.overrideDefaultStreamReadConstraints( StreamReadConstraints.builder().maxStringLength(100000000).build()); 
   }
}


And that solved it.

