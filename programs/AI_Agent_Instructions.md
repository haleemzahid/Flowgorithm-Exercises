# Instructions for AI Agents: Creating 20 Flowgorithm Programs

This document provides step-by-step instructions for AI agents to create 20 Flowgorithm programs based on user-provided topics. Follow these guidelines to ensure consistency and quality.

## Workflow Overview
1. **Understand the User's Request**:
   - The user will provide topics or themes for the programs.
   - Each program should demonstrate logical operations, such as combining conditions with AND & OR.

  - Programs should be fun, engaging, and student-friendly. Use creative prompts and playful outputs, especially for activities involving loops, arithmetic, or tables.

2. **Plan the Programs**:
   - Create a list of 20 program names based on the provided topics.
   - Ensure the names are descriptive and numbered (e.g., `Program1_Name`, `Program2_Name`).

3. **Create the Programs**:
   - Use the Flowgorithm XML format to create each program.
   - Ensure each program includes:
     - Input prompts for user interaction.
     - Logical conditions using AND & OR.
     - Clear and engaging output messages.

4. **Save the Programs**:
   - Save each program in the appropriate directory with a `.fprg` extension.
   - Follow the naming convention: `ProgramX_DescriptiveName.fprg`.

5. **Verify Completion**:
   - Ensure all 20 programs are created and saved.
   - Confirm the programs are logically correct and meet the user's requirements.

## Detailed Steps

### Step 1: Understand the User's Request
- Carefully read the user's instructions.
- Clarify any ambiguities before proceeding.

 - Make programs enjoyable for students. Use friendly language, emojis, and playful messages where appropriate.

### Step 2: Plan the Programs
- Create a list of 20 program names based on the user's topics.
- Example:
  1. `Program1_NamazEligibilityChecker`
  2. `Program2_WeatherActivitySuggester`
  3. `Program3_WeekendPlanner`
  ...

### Step 3: Create the Programs
- For each program:
  1. Use the Flowgorithm XML structure.
  2. Include input prompts for user interaction.
  3. Use logical conditions (AND & OR) to make decisions.
  4. Provide clear and engaging output messages.

 - For loop and arithmetic activities, make the experience interactive and fun. For example, use countdowns with "Liftoff! 🚀", multiplication tables with "Math magic complete! ✨", and counting games with positive reinforcement.

- Example Program:
  ```xml
  <?xml version="1.0"?>
  <flowgorithm fileversion="2.11">
      <function name="Main" type="None" variable="" parameter=""/>
      <parameters/>
      <body>
          <declare name="age, isClean" type="Integer, Boolean" array="False, False" size=""/>
          <output expression="&quot;Welcome to the Namaz Eligibility Checker!&quot;"/>
          <output expression="&quot;Please enter your age:&quot;"/>
          <input variable="age"/>
          <output expression="&quot;Are you clean? (1 for Yes, 0 for No):&quot;"/>
          <input variable="isClean"/>
          <if expression="age &gt;= 7 AND isClean == 1">
              <then>
                  <output expression="&quot;You are eligible to perform Namaz!&quot;"/>
              </then>
              <else>
                  <output expression="&quot;You are not eligible to perform Namaz. Please ensure you meet the requirements.&quot;"/>
              </else>
          </if>
      </body>
  </flowgorithm>
  ```

### Step 4: Save the Programs
- Save each program in the appropriate directory (e.g., `if else/`).
- Use the naming convention: `ProgramX_DescriptiveName.fprg`.

### Step 5: Verify Completion
- Ensure all 20 programs are created and saved.
- Check for logical correctness and adherence to the user's requirements.

## Notes
- Maintain a consistent structure and style across all programs.
- Use engaging and age-appropriate language for prompts and outputs.
- If the user provides additional instructions, incorporate them into the programs.

 - Always prioritize making the programs enjoyable and accessible for students. Creativity and fun are encouraged in both prompts and outputs.

By following these instructions, AI agents can efficiently create high-quality Flowgorithm programs that meet the user's needs.
