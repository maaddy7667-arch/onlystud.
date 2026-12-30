<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>OnlyStud JEE Test Series</title>
  <style>
    :root {
      color-scheme: light;
      font-family: system-ui, sans-serif;
      background: #f3f6fb;
      color: #14213d;
    }
    * { box-sizing: border-box; }
    body { margin: 0; }
    header { background: #14213d; padding: 18px; border-bottom: 6px solid #fca311; }
    header a { color: #fff; font-size: 28px; font-weight: 800; text-decoration: none; }
    main { max-width: 720px; margin: auto; padding: 16px; }
    .box { background: #fff; border: 1px solid #cdd6e6; border-radius: 8px; padding: 16px; margin: 12px 0; }
    label.option { display: block; padding: 8px 0; }
    button, .btn {
      background: #fca311; color: #14213d; border: 0; border-radius: 6px;
      padding: 12px 22px; font: inherit; font-weight: 700; text-decoration: none;
      display: inline-block; cursor: pointer;
    }
    button:hover, .btn:hover { background: #f5b642; }
    .secondary { background: #e5eaf2; }
    #timer { position: sticky; top: 0; background: #f3f6fb; padding: 10px; font-weight: 700; z-index: 1; }
    textarea { width: 100%; min-height: 320px; padding: 10px; font: 14px/1.5 monospace; }
    .actions { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 14px; }
    .test-list { display: flex; flex-wrap: wrap; gap: 8px; }
    .test-list button { padding: 9px 13px; }
    .muted { color: #52617a; }
    .error { color: #a32121; font-weight: 600; }
  </style>
</head>
<body>
  <header><a href="#" id="brand">OnlyStud</a></header>
  <main id="app"></main>

  <script>
    "use strict";
    const SUBJECTS = ["Physics", "Chemistry", "Mathematics"];
    const STORAGE_KEY = "onlystud-questions-v1";
    const FULL_TEST_COUNT = 5;
    const SUBJECT_TEST_COUNT = 10;
    const FULL_TEST_SECONDS = 3 * 60 * 60;
    const SUBJECT_TEST_SECONDS = 60 * 60;
    const SAMPLE = [
      "Physics|MCQ|SI unit of electric flux?|N m²/C|N/C|C/m²|V/m|1",
      "Physics|MCQ|What is the dimensional formula of Planck's constant?|MLT⁻¹|ML²T⁻²|ML²T⁻¹|M⁰L⁰T⁰|3",
      "Physics|MCQ|A wire's length and cross-sectional area are both doubled. Its resistance becomes|R/2|R|2R|4R|2",
      "Physics|MCQ|At what angle of projection is the range maximum on level ground?|30°|60°|90°|45°|4",
      "Physics|MCQ|The centripetal acceleration of an object moving at speed v in a circle of radius r is|vr|v²/r|r/v²|v/r²|2",
      "Physics|MCQ|Work done by a constant force F over displacement s at angle θ is|Fs cos θ|Fs sin θ|F/s|Fs tan θ|1",
      "Physics|MCQ|The equivalent capacitance of capacitors connected in parallel is|Their reciprocal sum|Their average|Their sum|Their product|3",
      "Physics|MCQ|The equivalent resistance of 6 Ω and 3 Ω connected in parallel is|1 Ω|2 Ω|3 Ω|9 Ω|2",
      "Physics|MCQ|An object is 30 cm from a convex lens of focal length 20 cm. The image distance is|12 cm|30 cm|60 cm|120 cm|3",
      "Physics|MCQ|If the amplitude of a sound wave doubles, its intensity becomes|2 times|4 times|8 times|Unchanged|2",
      "Physics|MCQ|The energy of a photon is|Directly proportional to wavelength|Independent of wavelength|Inversely proportional to wavelength|Proportional to wavelength squared|3",
      "Physics|MCQ|For an electromagnetic wave in vacuum, the ratio E/B is|c|1/c|c²|1|1",
      "Physics|MCQ|The magnetic force on a charge q moving at speed v in magnetic field B at angle θ is|qvB cos θ|qvB sin θ|qB/v|qv/B|2",
      "Physics|MCQ|Faraday's law gives induced emf as|dΦ/dt|Φt|-dΦ/dt|Φ/t|3",
      "Physics|MCQ|The rms speed of ideal gas molecules is proportional to|T|1/T|T²|√T|4",
      "Physics|MCQ|The molar heat capacity at constant volume of a monoatomic ideal gas is|3R/2|5R/2|R|7R/2|1",
      "Physics|MCQ|The fraction of a radioactive sample left after three half-lives is|1/2|1/8|1/6|1/3|2",
      "Physics|MCQ|In an n-type semiconductor, the majority charge carriers are|Holes|Protons|Electrons|Ions|3",
      "Physics|MCQ|At a height equal to Earth's radius above its surface, gravitational acceleration is|g/2|g/3|g/8|g/4|4",
      "Physics|MCQ|For simple harmonic motion, acceleration a at displacement x is|−ω²x|ωx|ω²x|−ωx|1",
      "Physics|INTEGER|A stone is dropped from rest from a height of 20 m. Take g = 10 m/s². Find its time of fall in seconds.|2",
      "Physics|INTEGER|Two resistors of 6 Ω and 3 Ω are connected in parallel. Find the equivalent resistance in Ω.|2",
      "Physics|INTEGER|A 4 Ω resistor is connected across a 12 V battery. Find the current in amperes.|3",
      "Physics|INTEGER|An electromagnetic wave has frequency 6 × 10¹⁴ Hz. Take c = 3 × 10⁸ m/s. Find its wavelength in nm.|500",
      "Physics|INTEGER|An object starts from rest and accelerates at 2 m/s² for 5 s. Find its final speed in m/s.|10",
      "Chemistry|MCQ|Number of moles in 36 g of water?|1|2|3|18|2",
      "Chemistry|MCQ|What is the atomic number of sodium?|10|12|11|23|3",
      "Chemistry|MCQ|What is the oxidation number of sulfur in H₂SO₄?|−2|+2|+4|+6|4",
      "Chemistry|MCQ|The volume occupied by one mole of an ideal gas at 273 K and 1 atm is approximately|11.2 L|22.4 L|44.8 L|1.0 L|2",
      "Chemistry|MCQ|The pH of 10⁻³ M hydrochloric acid is|1|2|3|11|3",
      "Chemistry|MCQ|The bond order of N₂ is|1|3|2|4|2",
      "Chemistry|MCQ|The hybridization of carbon in methane is|sp|sp²|dsp²|sp³|4",
      "Chemistry|MCQ|Which is a strong oxidizing agent in acidic solution?|KMnO₄|NaCl|H₂|H₂O|1",
      "Chemistry|MCQ|The approximate number of particles in one mole is|3.011 × 10²³|6.022 × 10²³|1.000 × 10²³|9.000 × 10²³|2",
      "Chemistry|MCQ|Across a period from left to right, atomic radius generally|Increases|Remains constant|Decreases|First decreases then increases|3",
      "Chemistry|MCQ|Which is a strong electrolyte in water?|NaCl|Glucose|Ethanol|Urea|1",
      "Chemistry|MCQ|A catalyst added to a system at equilibrium|Changes the equilibrium constant|Shifts equilibrium to products|Changes the equilibrium composition|Does not change the equilibrium composition|4",
      "Chemistry|MCQ|The half-life of a first-order reaction is|Independent of initial concentration|Proportional to initial concentration|Inversely proportional to initial concentration|Always zero|1",
      "Chemistry|MCQ|The initial product of an aldol addition is a|Carboxylic acid|β-hydroxy carbonyl compound|Haloalkane|Primary amine|2",
      "Chemistry|MCQ|The molecular formula of benzene is|C₆H₁₂|C₆H₁₄|C₆H₆|C₅H₆|3",
      "Chemistry|MCQ|BF₃ behaves as a Lewis acid because it|Donates a proton|Donates an electron pair|Has a complete octet on boron|Accepts an electron pair|4",
      "Chemistry|MCQ|An SN1 reaction is generally favored by a|Tertiary alkyl halide|Methyl halide|Primary alkyl halide|Vinyl halide|1",
      "Chemistry|MCQ|The coordination number of cobalt in [Co(NH₃)₆]³⁺ is|3|4|6|9|3",
      "Chemistry|MCQ|One faraday of charge corresponds to approximately|One mole of atoms|One mole of electrons|One electron|One coulomb|2",
      "Chemistry|MCQ|Colligative properties depend primarily on the|Identity of the solvent only|Color of the solute|Mass of the container|Number of dissolved solute particles|4",
      "Chemistry|INTEGER|How many moles of water are present in 18 g of H₂O?|1",
      "Chemistry|INTEGER|Find the pH of 10⁻⁴ M hydrochloric acid, assuming complete ionization.|4",
      "Chemistry|INTEGER|Find the oxidation number of manganese in KMnO₄.|7",
      "Chemistry|INTEGER|How many sigma bonds are present in one ethane molecule, C₂H₆?|7",
      "Chemistry|INTEGER|How many unpaired electrons are present in a ground-state O₂ molecule?|2",
      "Mathematics|MCQ|Sum of roots of x² - 7x + 12 = 0?|7|-7|12|-12|1",
      "Mathematics|MCQ|The derivative of x³ at x = 2 is|6|8|12|16|3",
      "Mathematics|MCQ|An indefinite integral of 2x with respect to x is|x² + C|2x² + C|x + C|2 + C|1",
      "Mathematics|MCQ|The determinant of [[1, 2], [3, 4]] is|2|−2|10|−10|2",
      "Mathematics|MCQ|The dot product of two perpendicular vectors is|1|−1|Their magnitudes multiplied|0|4",
      "Mathematics|MCQ|The value of sin 30° is|√3/2|1/2|1|0|2",
      "Mathematics|MCQ|The 10th term of the arithmetic sequence 3, 7, 11, ... is|35|37|39|43|3",
      "Mathematics|MCQ|The probability of getting exactly one head in one toss of a fair coin is|1/2|1/4|1|0|1",
      "Mathematics|MCQ|The distance between (0, 0) and (3, 4) is|3|4|7|5|4",
      "Mathematics|MCQ|The slope of the line 2x + 3y = 6 is|2/3|−2/3|3/2|−3/2|2",
      "Mathematics|MCQ|The limit of (x² − 1)/(x − 1) as x approaches 1 is|2|0|1|Does not exist|1",
      "Mathematics|MCQ|The maximum value of x(10 − x) for real x is|10|20|25|100|3",
      "Mathematics|MCQ|The roots of x² + 1 = 0 are|1 and −1|i and −i|0 and 1|No complex roots|2",
      "Mathematics|MCQ|The sum of the first n positive integers is|n²|n(n − 1)/2|2n|n(n + 1)/2|4",
      "Mathematics|MCQ|The slope of the tangent to y = x² at x = 3 is|3|5|6|9|3",
      "Mathematics|MCQ|For positive x and y, logₐ(xy) equals|logₐx − logₐy|logₐx + logₐy|logₐx × logₐy|logₐ(x + y)|2",
      "Mathematics|MCQ|The determinant of a 2 × 2 identity matrix is|1|0|2|−1|1",
      "Mathematics|MCQ|The value of ⁵C₂ is|5|8|10|20|3",
      "Mathematics|MCQ|The common ratio of the geometric sequence 2, 4, 8, ... is|1|2|4|6|2",
      "Mathematics|MCQ|The magnitude of the vector (3, 4) is|3|4|7|5|4",
      "Mathematics|INTEGER|Find the sum of the roots of x² − 9x + 20 = 0.|9",
      "Mathematics|INTEGER|Find the value of the derivative of x⁴ at x = 2.|32",
      "Mathematics|INTEGER|Find the determinant of the matrix [[2, 1], [1, 2]].|3",
      "Mathematics|INTEGER|How many real roots does x² − 5x + 6 = 0 have?|2",
      "Mathematics|INTEGER|Evaluate the definite integral of x from 0 to 2.|2"
    ].join("\n");
    const app = document.getElementById("app");
    let storageWarning = "";
    let questionsText = loadQuestions();
    let timerHandle = null;

    function loadQuestions() {
      try {
        return localStorage.getItem(STORAGE_KEY) ?? SAMPLE;
      } catch {
        storageWarning = "Browser storage is unavailable. Changes may not persist; download questions.txt to keep a copy.";
        return SAMPLE;
      }
    }

    function parseQuestions(text) {
      return text.split(/\r?\n/).slice(0, 300).flatMap((line, index) => {
        if (!line.trim()) return [];
        const fields = line.split("|");
        if (fields[1] === "MCQ" && fields.length === 8) {
          const answer = Number(fields[7]);
          if (!Number.isInteger(answer) || answer < 1 || answer > 4) return [];
          return [{
            subject: fields[0], type: "MCQ", text: fields[2],
            options: fields.slice(3, 7), answer: answer - 1, index
          }];
        }
        if (fields[1] === "INTEGER" && fields.length === 4) {
          const answer = Number(fields[3]);
          if (!Number.isSafeInteger(answer)) return [];
          return [{ subject: fields[0], type: "INTEGER", text: fields[2], answer, index }];
        }
        if (fields.length === 7) {
          const answer = Number(fields[6]);
          if (!Number.isInteger(answer) || answer < 1 || answer > 4) return [];
          return [{
            subject: fields[0], type: "MCQ", text: fields[1],
            options: fields.slice(2, 6), answer: answer - 1, index
          }];
        }
        return [];
      });
    }

    function stopTimer() {
      if (timerHandle !== null) {
        clearInterval(timerHandle);
        timerHandle = null;
      }
    }

    function addText(parent, tag, text, className) {
      const element = document.createElement(tag);
      if (className) element.className = className;
      element.textContent = text;
      parent.append(element);
      return element;
    }

    function seededShuffle(items, seedText) {
      const shuffled = items.slice();
      let state = 2166136261;
      for (let i = 0; i < seedText.length; i++) {
        state = Math.imul(state ^ seedText.charCodeAt(i), 16777619);
      }
      if (state === 0) state = 1;
      for (let i = shuffled.length - 1; i > 0; i--) {
        state = (Math.imul(state, 1664525) + 1013904223) >>> 0;
        const j = state % (i + 1);
        [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
      }
      return shuffled;
    }

    function appendTestButtons(parent, count, makeTest, label) {
      const list = document.createElement("div");
      list.className = "test-list";
      for (let number = 1; number <= count; number++) {
        const button = document.createElement("button");
        button.textContent = `${label} ${number}`;
        button.addEventListener("click", () => startTest(makeTest(number)));
        list.append(button);
      }
      parent.append(list);
    }

    function renderHome() {
      stopTimer();
      app.replaceChildren();
      addText(app, "h1", "JEE test series");
      addText(app, "p", "Marking: +4 correct, -1 wrong, 0 skipped.");
      if (storageWarning) addText(app, "p", storageWarning, "muted");
      const questions = parseQuestions(questionsText);
      const fullTests = document.createElement("section");
      fullTests.className = "box";
      addText(fullTests, "h2", "Full tests");
      addText(fullTests, "p", `${questions.length} questions · 3 hours per test`);
      if (questions.length) {
        appendTestButtons(
          fullTests,
          FULL_TEST_COUNT,
          number => ({ label: `Full Test ${number}`, subject: null, variant: `full-${number}`, durationSeconds: FULL_TEST_SECONDS }),
          "Full Test"
        );
      }
      app.append(fullTests);

      for (const subject of SUBJECTS) {
        const count = questions.filter(q => q.subject === subject).length;
        const box = document.createElement("section");
        box.className = "box";
        addText(box, "h2", subject);
        addText(box, "p", `${count} questions · 1 hour per test`);
        if (count) {
          appendTestButtons(
            box,
            SUBJECT_TEST_COUNT,
            number => ({ label: `${subject} Test ${number}`, subject, variant: `${subject}-${number}`, durationSeconds: SUBJECT_TEST_SECONDS }),
            "Test"
          );
        }
        app.append(box);
      }
      const edit = document.createElement("button");
      edit.className = "secondary";
      edit.textContent = "Edit questions";
      edit.addEventListener("click", renderEditor);
      app.append(edit);
    }

    function startTest(test) {
      stopTimer();
      const source = parseQuestions(questionsText).filter(q => !test.subject || q.subject === test.subject);
      const questions = seededShuffle(source, test.variant).map(question => {
        if (question.type !== "MCQ") return question;
        const optionOrder = seededShuffle([0, 1, 2, 3], `${test.variant}-options-${question.index}`);
        return {
          ...question,
          options: optionOrder.map(index => question.options[index]),
          answer: optionOrder.indexOf(question.answer)
        };
      });
      if (!questions.length) return renderHome();

      app.replaceChildren();
      addText(app, "h1", test.label);
      const timer = addText(app, "div", "", "");
      timer.id = "timer";
      const form = document.createElement("form");
      form.addEventListener("submit", event => {
        event.preventDefault();
        stopTimer();
        const answers = questions.map(q => {
          if (q.type === "MCQ") {
            const selected = form.querySelector(`input[name="q${q.index}"]:checked`);
            return { answered: Boolean(selected), value: selected ? Number(selected.value) : -1 };
          }
          const input = form.querySelector(`input[name="q${q.index}"]`);
          const value = input.value.trim();
          if (!value) return { answered: false, value: -1 };
          return {
            answered: true,
            value: /^-?\d+$/.test(value) && Number.isSafeInteger(Number(value)) ? Number(value) : null,
            display: value
          };
        });
        renderResult(test, questions, answers);
      });

      for (let number = 0; number < questions.length; number++) {
        const question = questions[number];
        const box = document.createElement("section");
        box.className = "box";
        const prompt = document.createElement("p");
        const bold = document.createElement("b");
        bold.textContent = `Q${number + 1}. `;
        prompt.append(bold, document.createTextNode(question.text));
        box.append(prompt);
        if (!test.subject) addText(box, "p", question.subject, "muted");
        if (question.type === "MCQ") {
          question.options.forEach((option, optionIndex) => {
            const label = document.createElement("label");
            label.className = "option";
            const input = document.createElement("input");
            input.type = "radio";
            input.name = `q${question.index}`;
            input.value = String(optionIndex);
            label.append(input, document.createTextNode(` ${option}`));
            box.append(label);
          });
        } else {
          const label = document.createElement("label");
          label.className = "option";
          label.textContent = "Integer answer: ";
          const input = document.createElement("input");
          input.type = "text";
          input.inputMode = "numeric";
          input.autocomplete = "off";
          input.name = `q${question.index}`;
          input.setAttribute("aria-label", `Integer answer for question ${number + 1}`);
          label.append(input);
          box.append(label);
        }
        form.append(box);
      }

      const submit = document.createElement("button");
      submit.textContent = "Submit test";
      form.append(submit);
      app.append(form);

      let seconds = test.durationSeconds;
      const tick = () => {
        const hours = Math.floor(seconds / 3600);
        const minutes = Math.floor((seconds % 3600) / 60);
        const remainingSeconds = seconds % 60;
        timer.textContent = `Time left: ${hours}:${String(minutes).padStart(2, "0")}:${String(remainingSeconds).padStart(2, "0")}`;
        if (seconds-- <= 0) form.requestSubmit();
      };
      tick();
      timerHandle = setInterval(tick, 1000);
    }

    function renderResult(test, questions, answers) {
      app.replaceChildren();
      addText(app, "h1", `${test.label} result`);
      let right = 0;
      let wrong = 0;
      questions.forEach((question, index) => {
        const pick = answers[index];
        if (pick.answered && pick.value === question.answer) right++;
        else if (pick.answered) wrong++;

        const box = document.createElement("section");
        box.className = "box";
        const prompt = document.createElement("p");
        const bold = document.createElement("b");
        bold.textContent = `Q${index + 1}. `;
        prompt.append(bold, document.createTextNode(question.text));
        box.append(prompt);
        if (!test.subject) addText(box, "p", question.subject, "muted");
        const response = document.createElement("p");
        const pickedText = !pick.answered
          ? "Skipped"
          : question.type === "MCQ"
            ? question.options[pick.value]
            : pick.display;
        const correctText = question.type === "MCQ"
          ? question.options[question.answer]
          : String(question.answer);
        response.append(
          document.createTextNode(`Your answer: ${pickedText}`),
          document.createElement("br"),
          document.createTextNode(`Correct answer: ${correctText}`)
        );
        box.append(response);
        app.append(box);
      });
      addText(app, "h2", `Score: ${4 * right - wrong} / ${4 * questions.length}`);
      addText(app, "p", `${right} correct, ${wrong} wrong, ${questions.length - right - wrong} skipped`);
      const back = document.createElement("button");
      back.textContent = "Back to tests";
      back.addEventListener("click", renderHome);
      app.append(back);
    }

    function renderEditor(message = "") {
      stopTimer();
      app.replaceChildren();
      addText(app, "h1", "Edit questions");
      const note = document.createElement("p");
      note.className = "muted";
      note.textContent = "One question per line. MCQ: Subject|MCQ|Question|A|B|C|D|Correct option (1 to 4). Integer: Subject|INTEGER|Question|Correct integer. Subjects: Physics, Chemistry, Mathematics. Do not use | inside a question or answer. The original Subject|Question|A|B|C|D|Correct option format is also supported.";
      app.append(note);
      if (message) addText(app, "p", message, "error");

      const form = document.createElement("form");
      const textarea = document.createElement("textarea");
      textarea.name = "data";
      textarea.spellcheck = false;
      textarea.value = questionsText;
      form.append(textarea);
      const actions = document.createElement("div");
      actions.className = "actions";
      const save = document.createElement("button");
      save.textContent = "Save questions";
      const exportButton = document.createElement("button");
      exportButton.type = "button";
      exportButton.className = "secondary";
      exportButton.textContent = "Download questions.txt";
      exportButton.addEventListener("click", () => downloadQuestions(textarea.value));
      const back = document.createElement("button");
      back.type = "button";
      back.className = "secondary";
      back.textContent = "Back to tests";
      back.addEventListener("click", renderHome);
      actions.append(save, exportButton, back);
      form.append(actions);
      form.addEventListener("submit", event => {
        event.preventDefault();
        questionsText = textarea.value;
        try {
          localStorage.setItem(STORAGE_KEY, questionsText);
          renderEditor("Saved in this browser.");
        } catch {
          renderEditor("Could not save in this browser. Download questions.txt to keep a copy.");
        }
      });
      app.append(form);
    }

    function downloadQuestions(text) {
      const blob = new Blob([text], { type: "text/plain;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const link = document.createElement("a");
      link.href = url;
      link.download = "questions.txt";
      link.click();
      URL.revokeObjectURL(url);
    }

    document.getElementById("brand").addEventListener("click", event => {
      event.preventDefault();
      renderHome();
    });
    renderHome();
  </script>
</body>
</html>
