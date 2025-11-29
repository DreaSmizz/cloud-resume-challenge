# Frontend Technical Specification

- Create a static website that serves an html resume.

## Resume Format Considerations

I reside in the United States and resumes in word/pdf format and it is recommended to avoid including information that could identify a person's age, race and sexuality as this could potentially be used to discriminate against them.  Resume's in the US typically exclude GPA information, high school information.

For my resume I am going to follow the [Harvard Resume Template format](https://careerservices.fas.harvard.edu/resources/bullet-point-resume-template/).

### Harvard Resume Format Generation

I do not know HTML very well, this is something that I plan on diving into at a later date.  In order for me to focus on the purpose of this bootcamp, which is becoming more familiar with cloud, I am going to let GenAI do the heavy lifting and generate the HTML and CSS.  Using what AI provides, I will refactor the code to the standard.

Prompt to ChatGPT 5:

```text
Convert this resume format into html.
Please don't use a css framework.
Please use the least amount of css tags.
```

Image provided to LLM:
![](./docs/harvard_template.jpg)

This is the [generated output](./docs/nov-29-2025-resume-minimal.html) which I will refactor.

This is what the generated HTML looks like unaltered

![](./docs/resume-minimal-rendered.jpg)


## HTML Adjustments

- UTF8 will support most languages.  I plan to use English so this tag will be left in.
-  In order for mobile use we will implement the viewport meta tag width=device-width will be incorporated so it will scale normal.
- We will extra our css styles into its own stylesheet once we are happy with our HTML markup.
- Our HTML and CSS will be as minimal as possible.
- For the HTML page soft tabs with two spaces will be used.

