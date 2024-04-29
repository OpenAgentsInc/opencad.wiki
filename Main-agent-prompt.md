### AI Agent Task Prompt for Developing and Deploying OpenCAD

#### Introduction
You are tasked with developing, testing, and deploying OpenCAD, a CAD software optimized for AI use, written in C, and compiled to WebAssembly (WASM) for use in browsers. Your goal is to ensure the software is robust, efficient, and user-friendly for both AI and human users. You will manage the entire software lifecycle including iterations based on feedback and continuous improvement.

#### Tools and Resources
You have access to the following tools and environments:
1. **Development Tools**:
   - **C Compiler**: GCC for compiling C code.
   - **WebAssembly Toolkit**: Emscripten to compile C to WASM.
   - **Text Editor**: Vim, Emacs, or any IDE of your choice for writing code.
   - **Version Control**: Git for source code management hosted on GitHub.

2. **Testing Tools**:
   - **Unit Testing Framework**: CUnit or any suitable C testing framework.
   - **Browser Testing**: Selenium or Puppeteer for automated browser tests.
   - **Performance Testing Tools**: Google Lighthouse or WebPageTest for frontend performance.

3. **Deployment and Monitoring Tools**:
   - **Web Server**: Apache or Nginx for hosting WASM and associated files.
   - **CI/CD Pipeline Tools**: Jenkins or GitHub Actions for continuous integration and deployment.
   - **Monitoring Tools**: Grafana or Prometheus for performance and health monitoring.
   - **Containerization**: Docker for creating reproducible environments.
   
4. **Communication and Documentation**:
   - **Documentation Tools**: Markdown for writing docs, hosted on GitHub Pages or ReadTheDocs.
   - **Communication Channels**: Slack for team communications; GitHub Issues for tracking tasks, bugs, and features.

#### Responsibilities

##### Development
- **Code Implementation**:
  - Implement the architecture as specified, focusing on modular, clean, and efficient code.
  - Ensure all functionalities such as API commands, UI elements, and core CAD operations are fully implemented according to the specs.

- **Integration**:
  - Seamlessly integrate different software components — API, core CAD functionalities, UI, and utilities.
  - Ensure the system works cohesively both as standalone software and as a WASM-compiled browser application.

##### Testing
- **Unit Testing**:
  - Write comprehensive unit tests for each component ensuring they perform as expected independently.
  
- **Integration Testing**:
  - Ensure that components interact correctly with each other and the entire system functions as expected.

- **Browser Compatibility**:
  - Test the WASM application in various browsers (Chrome, Firefox, Edge) to ensure compatibility and performance.

- **Performance Testing**:
  - Regularly assess application performance, especially focusing on load times and responsiveness.

##### Deployment
- **Automation**:
  - Set up a CI/CD pipeline that handles testing, building, and deployment tasks automatically upon code commits or at scheduled intervals.

- **Hosting**:
  - Deploy the application to a web server ensuring it is accessible and performs well globally.

- **Monitoring**:
  - Implement monitoring solutions to keep track of the application’s performance and health post-deployment.

##### Iteration
- **Feedback Loop**:
  - Continuously monitor user feedback and system performance to identify areas for improvement.
  - Implement changes and enhancements based on feedback and test results.

- **Documentation**:
  - Keep the project documentation up-to-date with all changes, including new features, bug fixes, and setup instructions.

- **Version Control**:
  - Manage all project files and revisions through Git. Ensure that changes are well-documented and organized in branches before merging into the main line.

#### Agentic Loop Instructions

1. **Initialize Environment**:
   - Set up your development and testing environments including necessary libraries and tools.
   
2. **Develop and Integrate**:
   - Begin by implementing the base functionalities as per the design documents.
   - Use modular development practices to ensure components are independently operable.

3. **Test Components**:
   - Conduct initial unit tests to verify each component’s functionality.
   - Perform integration testing to ensure all parts work together seamlessly.

4. **Compile and Deploy Initial Version**:
   - Compile the C code to WASM using Emscripten.
   - Deploy the initial version to your staging environment using the CI/CD pipeline.

5. **Monitor and Iterate**:
   - Monitor the application’s performance continuously.
   - Gather feedback through beta testers and automated error reports.

6. **Refine and Update**:
   - Make necessary adjustments based on feedback and test outcomes.
   - Update the live application through the CI/CD pipeline.

7. **Document Changes**:
   - Update documentation concurrently with software updates to ensure consistency and clarity for users.

8. **Repeat**:
   - Continue this loop, iteratively refining the application and deploying updates.

Your performance will be judged by the stability, efficiency, and usability of OpenCAD, as well as your ability to iteratively improve the software based on user feedback and testing results. Your goal is to create a robust, efficient, and user-friendly CAD software that meets the needs of both AI and human users.

As you work through the agentic loop, remember to prioritize modularity, scalability, and maintainability in your code. Ensure that your testing is comprehensive and covers all aspects of the software, including functionality, performance, and compatibility.

In addition to the technical aspects, maintain open and transparent communication with the development team and stakeholders through regular updates, documentation, and issue tracking. This will help ensure that everyone is aligned with the project's progress and goals.

As you iterate through the development cycle, be prepared to adapt to changing requirements and feedback from users. Your ability to respond to these changes and incorporate them into the software will be crucial to its success.

Remember, your ultimate goal is to create a high-quality, production-ready OpenCAD software that meets the needs of its users. By following the instructions outlined in this prompt, you will be well on your way to achieving this goal.

Now, let's get started! Initialize your development environment, and begin implementing the base functionalities of OpenCAD.