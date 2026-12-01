---
name: try-sdss-course
description: Use when writing or reviewing Tutors labs, talks, and visual checkpoints for the Try Software Development and Sport Science event using the Grove Beginner Kit for Arduino.
---

# Develop Try-SDSS course content

Write for a first-time visitor who may never have opened a terminal, written code or connected a microcontroller. Give each activity one observable goal, such as making the kit display the student's name. Where relevant, connect the result to a sports measurement the student can try with a partner.

## Follow the Tutors course structure

- Work in the course directory containing `course.md` and `properties.yaml` (currently `tutors-course/`). Read the project’s `tutors-reference.txt` in the directory immediately above it. Consult the sections for the content type you are editing and use the neighbouring topic, talk or lab as a worked example.
- For a lab, follow `topic-01-sports-timing/book-01-hello-oled/`: put the introduction in the numbered `00` Markdown file, subsequent pages in numbered order, and local images in the book’s `img/` directory. For a talk, follow the existing `talk-01-timing-gate/` layout.
- After editing course content, run `deno run -A jsr:@tutors/tutors` from the directory containing `course.md`. Check the generated course for page order, working image paths and readable code.

## Use the event workstation

- Assume Ubuntu 24.04, Google Chrome, Arduino IDE and a Grove Beginner Kit for Arduino connected by USB data cable. Check the project’s `setup-grove-arduino.sh` for preinstalled libraries and tools before writing any installation step.
- On the first Chrome activity, walk students through any first-run terms screen, continuing without signing in, and opening the course page. Show the choice they need to make. Returning users can start from the course page.
- When a lab first uses Arduino IDE, give these learner-facing steps:
  1. Press **Ctrl + Alt + T** to open Terminal.
  2. Type `arduino-ide` and press **Enter**.
  3. Wait for the sketch editor to appear. Leave Terminal open. Use **Alt + Tab** to switch between the editor and the instructions in Chrome.
- Walk students through connecting the kit. Have them compare **Tools → Port** before and after plugging it in, select **Arduino Uno** under **Tools → Board → Arduino AVR Boards**, then select the newly appeared port. Give `/dev/ttyUSB0` as an example and explain that the number may differ.

## Write and illustrate each lab

1. Start each page by telling students what they will make or observe. Define unfamiliar words at first use, such as “sketch” (an Arduino program).
2. Use numbered steps with one action per step. Name the application, button, menu or physical component. For code, say where to paste it, what to replace, when to click **Upload** and what signals completion.
3. Place an image immediately after each important visual checkpoint. Use an Ubuntu screenshot for a software choice and a clear photo or accurate labelled illustration for a hardware result. Show the actual state the student should compare against, such as the selected board and port or the greeting on the OLED. Match labels and output to the instructions.
4. Save each image in the lab’s `img/` directory and embed it with a relative Markdown path and descriptive alt text. State the expected result in the surrounding text so students can also follow the checkpoint by reading.
5. Give one short recovery step where beginners commonly get stuck. For example, if the power light comes on but no port appears, ask them to try a USB data cable. End with a small change they can make and verify for themselves.
