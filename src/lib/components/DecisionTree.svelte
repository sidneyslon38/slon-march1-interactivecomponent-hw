<script>
    let { quizTitle = 'How Do You Feel About Waymo?' } = $props();

    // $state: stores user selections
    let a1 = $state('');
    let a2 = $state('');
    let a3 = $state('');
    let a4 = $state('');
    let a5 = $state('');

    const questions = [
        'If a friend suggested taking a Waymo, would you say yes?',
        "Do you trust AI to handle NYC's unpredictable streets — potholes, cyclists, jaywalkers, etc.?",
        "Does Waymo's safety record (10x fewer serious crashes than human drivers) ease any concerns?",
        'Do you think the benefits of AI outweigh the risk of job losses?',
        'Do you think driverless taxis fit in with NYC culture?'
    ];

    // $derived: computes values from state
    let answers = $derived([a1, a2, a3, a4, a5]);
    let yesCount = $derived(answers.filter((answer) => answer === 'yes').length);
    let noCount = $derived(answers.filter((answer) => answer === 'no').length);
    let allAnswered = $derived(answers.every(Boolean));

    // First half done: extreme outcomes + a TODO for the middle outcomes
    let result = $derived(
        !allAnswered
            ? ''
            : yesCount === 5
                ? "You're a strong supporter"
                : noCount === 5
                    ? "You're opposed to it"
                    : yesCount === 4 && noCount === 1
                        ? "You're a supporter"
                        : yesCount === 1 && noCount === 4
                            ? "You're mostly opposed"
                            : yesCount === 3 && noCount === 2
                                ? "You're cautiously open"
                                : yesCount === 2 && noCount === 3
                                    ? "You're mostly skeptical"
                                    : 'You have mixed feelings'
    );
</script>

<section class="decision-tree">

<div class="title">
    <h2>{quizTitle}</h2>
</div>

    <form>
        <fieldset>
            <legend>{questions[0]}</legend>
            <div class="options" role="radiogroup" aria-label="Question 1 answer">
                <label>
                    <input type="radio" name="q1" bind:group={a1} value="yes" />
                    Yes
                </label>
                <label>
                    <input type="radio" name="q1" bind:group={a1} value="no" />
                    No
                </label>
            </div>
        </fieldset>

        {#if a1}
            <fieldset>
                <legend>{questions[1]}</legend>
                <div class="options" role="radiogroup" aria-label="Question 2 answer">
                    <label>
                        <input type="radio" name="q2" bind:group={a2} value="yes" />
                        Yes
                    </label>
                    <label>
                        <input type="radio" name="q2" bind:group={a2} value="no" />
                        No
                    </label>
                </div>
            </fieldset>
        {/if}

        {#if a2}
            <fieldset>
                <legend>{questions[2]}</legend>
                <div class="options" role="radiogroup" aria-label="Question 3 answer">
                    <label>
                        <input type="radio" name="q3" bind:group={a3} value="yes" />
                        Yes
                    </label>
                    <label>
                        <input type="radio" name="q3" bind:group={a3} value="no" />
                        No
                    </label>
                </div>
            </fieldset>
        {/if}

        {#if a3}
            <fieldset>
                <legend>{questions[3]}</legend>
                <div class="options" role="radiogroup" aria-label="Question 4 answer">
                    <label>
                        <input type="radio" name="q4" bind:group={a4} value="yes" />
                        Yes
                    </label>
                    <label>
                        <input type="radio" name="q4" bind:group={a4} value="no" />
                        No
                    </label>
                </div>
            </fieldset>
        {/if}

        {#if a4}
            <fieldset>
                <legend>{questions[4]}</legend>
                <div class="options" role="radiogroup" aria-label="Question 5 answer">
                    <label>
                        <input type="radio" name="q5" bind:group={a5} value="yes" />
                        Yes
                    </label>
                    <label>
                        <input type="radio" name="q5" bind:group={a5} value="no" />
                        No
                    </label>
                </div>
            </fieldset>
        {/if}
    </form>

    <div class="result">
    {#if allAnswered}
        <p><strong>Result:</strong> {result}</p>
    {/if}
    </div>
</section>

<style>
    .title {
        text-align: center;
        margin-bottom: var(--spacing-lg);
    }

    .decision-tree {
        margin: var(--spacing-lg) 0;
        padding: var(--spacing-md);
        border: 1px solid var(--color-light-gray);
        border-radius: 8px;
    }

    fieldset {
        margin: 0 0 var(--spacing-md) 0;
        padding: var(--spacing-sm);
        border: 1px solid var(--color-light-gray);
    }

    legend {
        font-weight: 600;
        margin-bottom: var(--spacing-xs);
    }

    .options {
        display: flex;
        gap: var(--spacing-md);
        align-items: center;
    }

    .options label {
        display: inline-flex;
        align-items: center;
        gap: 0.4rem;
        font-size: var(--font-size-sm);
    }

    .result {
        text-align: center;
    }
</style>