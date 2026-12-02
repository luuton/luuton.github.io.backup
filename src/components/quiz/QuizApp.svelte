<script lang="ts">
import { onMount } from "svelte";
import { quizCatalogue, quizChapters } from "../../data/quiz/computer-network";
import type { QuizQuestion } from "../../data/quiz/types";
import {
	type ChapterProgress,
	getChapterProgress,
	getQuestionAnswer,
	getWrongQuestions,
	loadState,
	type OptionKey,
	type QuizState,
	recordAnswer,
	resetState,
	shuffle,
} from "../../utils/quiz-storage";

const catalogue = quizCatalogue;
const chapters = quizChapters;

const OPTION_KEYS: OptionKey[] = ["A", "B", "C", "D"];

type Mode = "practice" | "random" | "wrong";

let state = $state<QuizState>(createEmptyState());
let loaded = $state(false);

let mode = $state<Mode>("practice");
let chapterId = $state<string>(chapters[0]?.id ?? "");
let pool = $state<QuizQuestion[]>([]);
let index = $state(0);
let selected = $state<OptionKey | null>(null);
let revealed = $state(false);
let showExplanation = $state(false);
let summaryOpen = $state(false);
let listOpen = $state(false);

function createEmptyState(): QuizState {
	return {
		version: 1,
		attempts: {},
		stats: { answered: 0, correct: 0 },
		wrong: {},
	};
}

const chapterMap = new Map(chapters.map((chapter) => [chapter.id, chapter]));
const chapterOf = new Map(
	chapters.flatMap((chapter) =>
		chapter.questions.map((question) => [question.id, chapter] as const),
	),
);

/** 手机端章节列表默认折叠，避免一屏全是章节 */
let chapterListOpen = $state(false);

const current = $derived<QuizQuestion | undefined>(pool[index]);
const total = $derived(pool.length);
const progressPct = $derived(
	total ? Math.round(((index + 1) / total) * 100) : 0,
);

function buildPool(): QuizQuestion[] {
	if (mode === "random") return shuffle(chapters.flatMap((c) => c.questions));
	if (mode === "wrong") return getWrongQuestions(state, chapters);
	const chapter = chapterMap.get(chapterId);
	return chapter ? chapter.questions.slice() : [];
}

function setMode(next: Mode) {
	mode = next;
	pool = buildPool();
	index = 0;
	syncFromState();
}

function selectChapter(id: string) {
	mode = "practice";
	chapterId = id;
	pool = buildPool();
	index = 0;
	syncFromState();
}

function syncFromState() {
	const question = pool[index];
	if (!question) {
		selected = null;
		revealed = false;
		showExplanation = false;
		return;
	}
	const previous = getQuestionAnswer(state, question.id);
	selected = previous ?? null;
	revealed = previous !== undefined;
	showExplanation = revealed;
}

function choose(choice: OptionKey) {
	if (!current || revealed) return;
	selected = choice;
	recordAnswer(state, current, choice);
	revealed = true;
	showExplanation = true;
	state = { ...state };
}

/** 是否已经完成本轮：所有题目都已作答 */
const poolComplete = $derived(
	pool.every((question) => getQuestionAnswer(state, question.id)),
);

function next() {
	if (index < total - 1) {
		index += 1;
		syncFromState();
		return;
	}
	// 最后一题：只有整轮都答过才弹出小结
	if (poolComplete) summaryOpen = true;
}

function prev() {
	if (index > 0) {
		index -= 1;
		syncFromState();
	}
}

function jumpTo(question: QuizQuestion) {
	const position = pool.findIndex((item) => item.id === question.id);
	if (position !== -1) {
		index = position;
		syncFromState();
	}
	listOpen = false;
}

function isCorrect(question: QuizQuestion, choice: OptionKey | null): boolean {
	return choice !== null && choice === question.answer;
}

function optionClass(key: OptionKey): string {
	if (!current) return "";
	if (!revealed)
		return "hover:border-[var(--primary)] hover:bg-[var(--btn-plain-bg-hover)]";
	const isAnswer = key === current.answer;
	const isPicked = key === selected;
	if (isAnswer)
		return "border-emerald-500 bg-emerald-500/10 text-emerald-700 dark:text-emerald-300";
	if (isPicked)
		return "border-rose-500 bg-rose-500/10 text-rose-700 dark:text-rose-300";
	return "opacity-55";
}

function resetProgress() {
	if (!confirm("确定清空本机保存的全部刷题记录吗？")) return;
	state = resetState();
	if (mode === "wrong") pool = [];
	syncFromState();
}

const progressByChapter = $derived.by((): Record<string, ChapterProgress> => {
	const map: Record<string, ChapterProgress> = {};
	for (const chapter of chapters) {
		map[chapter.id] = getChapterProgress(state, chapter);
	}
	return map;
});

/** 本轮答对数（按题目去重，重复练习也正确） */
const correctInPool = $derived(
	pool.filter((question) =>
		isCorrect(question, getQuestionAnswer(state, question.id) ?? null),
	).length,
);
const accuracy = $derived(
	state.stats.answered
		? Math.round((state.stats.correct / state.stats.answered) * 100)
		: 0,
);

function chapterLabel(question: QuizQuestion): string {
	return chapterOf.get(question.id)?.id ?? "";
}

function handleKeydown(event: KeyboardEvent) {
	const target = event.target as HTMLElement | null;
	if (target && /^(INPUT|TEXTAREA|SELECT)$/.test(target.tagName)) return;
	const key = event.key.toUpperCase();
	if (key === "A" || key === "B" || key === "C" || key === "D") {
		event.preventDefault();
		choose(key as OptionKey);
	} else if (event.key === "Enter" || event.key === "ArrowRight") {
		if (revealed) {
			event.preventDefault();
			next();
		}
	} else if (event.key === "ArrowLeft" && index > 0) {
		event.preventDefault();
		prev();
	} else if (key === "E") {
		showExplanation = !showExplanation;
	}
}

onMount(() => {
	state = loadState();
	pool = buildPool();
	syncFromState();
	loaded = true;
	window.addEventListener("keydown", handleKeydown);
	return () => window.removeEventListener("keydown", handleKeydown);
});
</script>

<section class="quiz-root" aria-label={catalogue.title}>
	<div
		class="card-base p-4 md:p-5 mb-4 flex flex-wrap items-center gap-x-6 gap-y-3"
	>
		<div class="flex items-baseline gap-2">
			<span class="text-3xl font-bold text-[var(--primary)]">{accuracy}%</span>
			<span class="text-sm text-50">正确率</span>
		</div>
		<div class="h-8 w-px bg-black/10 dark:bg-white/15 hidden sm:block"></div>
		<div class="flex flex-wrap gap-x-6 gap-y-1 text-sm text-75">
			<span>累计作答 <b class="text-90">{state.stats.answered}</b> 次</span>
			<span>答对 <b class="text-90">{state.stats.correct}</b> 次</span>
			<span>错题本 <b class="text-90">{Object.keys(state.wrong).length}</b> 题</span>
			<span class="text-50">题库共 {catalogue.total} 题</span>
		</div>
		<button
			type="button"
			class="btn-plain scale-animation rounded-lg px-3 py-1.5 text-sm ml-auto"
			onclick={resetProgress}
		>
			清空记录
		</button>
	</div>

	<div
		class="grid grid-cols-1 lg:grid-cols-[280px_minmax(0,1fr)] gap-4 items-start"
	>
		<aside class="card-base p-3 lg:sticky lg:top-20">
			<div class="grid grid-cols-3 lg:grid-cols-1 gap-1.5 mb-3">
				<button
					type="button"
					class={mode === "practice" ? "mode-btn active" : "mode-btn"}
					onclick={() => setMode("practice")}
				>
					顺序练习
				</button>
				<button
					type="button"
					class={mode === "random" ? "mode-btn active" : "mode-btn"}
					onclick={() => setMode("random")}
				>
					随机抽题
				</button>
				<button
					type="button"
					class={mode === "wrong" ? "mode-btn active" : "mode-btn"}
					onclick={() => setMode("wrong")}
				>
					错题本
				</button>
			</div>

			<div>
				<button
					type="button"
					class="w-full flex items-center justify-between text-xs text-50 px-1 mb-2 lg:pointer-events-none"
					onclick={() => (chapterListOpen = !chapterListOpen)}
					aria-expanded={chapterListOpen}
				>
					<span>
						章节
						<span class="lg:hidden text-30">
							· {chapterMap.get(chapterId)?.id ?? ""} {chapterMap.get(chapterId)?.title ?? ""}
						</span>
					</span>
					<span class="lg:hidden text-30">{chapterListOpen ? "收起" : "展开"}</span>
				</button>
				<ul
					class:hidden={!chapterListOpen}
					class="lg:block max-h-[22rem] overflow-y-auto pr-1 hide-scrollbar space-y-1"
				>
					{#each chapters as chapter (chapter.id)}
						{@const progress = progressByChapter[chapter.id]}
						<li>
							<button
								type="button"
								class={[
									"chapter-btn",
									mode === "practice" && chapterId === chapter.id ? "active" : "",
								].join(" ")}
								onclick={() => selectChapter(chapter.id)}
							>
								<span class="flex items-center gap-2 min-w-0">
									<span class="text-xs font-mono text-50 shrink-0">{chapter.id}</span>
									<span class="truncate">{chapter.title}</span>
								</span>
								<span class="text-xs text-50 shrink-0">
									{progress?.answered ?? 0}/{progress?.total ?? chapter.count}
								</span>
							</button>
							<div
								class="h-1 rounded-full bg-black/5 dark:bg-white/10 mx-1 mt-1 overflow-hidden"
							>
								<div
									class="h-full rounded-full bg-[var(--primary)] transition-all"
									style={`width: ${progress && progress.total ? (progress.answered / progress.total) * 100 : 0}%`}
								></div>
							</div>
						</li>
					{/each}
				</ul>
			</div>
		</aside>

		<div class="card-base p-4 md:p-6 min-h-[24rem] flex flex-col">
			{#if !loaded}
				<div class="flex-1 flex items-center justify-center text-50">
					正在加载题库…
				</div>
			{:else if mode === "wrong" && pool.length === 0}
				<div
					class="flex-1 flex flex-col items-center justify-center gap-2 text-50 py-16"
				>
					<span class="text-4xl">🎉</span>
					<p>错题本是空的，继续保持！</p>
				</div>
			{:else if current}
				<div class="flex items-center gap-3 mb-4">
					<div class="text-sm text-50 shrink-0">
						{mode === "practice"
							? (chapterMap.get(chapterId)?.id ?? "")
							: mode === "random"
								? "随机"
								: "错题"}
						· {index + 1}/{total}
					</div>
					<div
						class="flex-1 h-1.5 rounded-full bg-black/5 dark:bg-white/10 overflow-hidden"
					>
						<div
							class="h-full rounded-full bg-[var(--primary)] transition-all duration-300"
							style={`width: ${progressPct}%`}
						></div>
					</div>
					<button
						type="button"
						class="btn-plain rounded-lg px-2 py-1 text-xs"
						onclick={() => (listOpen = !listOpen)}
					>
						题目列表
					</button>
				</div>

				{#if listOpen}
					<div
						class="mb-4 p-2 rounded-lg bg-black/[0.03] dark:bg-white/[0.05]"
					>
						<div
							class="grid grid-cols-[repeat(auto-fill,minmax(2.25rem,1fr))] gap-1 max-h-40 overflow-y-auto"
						>
							{#each pool as question, i (question.id)}
								{@const answer = getQuestionAnswer(state, question.id)}
								<button
									type="button"
									class={[
										"h-8 rounded-md text-xs font-mono transition-colors",
										i === index ? "bg-[var(--primary)] text-white" : "",
										i !== index && answer === undefined
											? "bg-black/5 dark:bg-white/10 text-50"
											: "",
										i !== index &&
										answer !== undefined &&
										answer === question.answer
											? "bg-emerald-500/20 text-emerald-700 dark:text-emerald-300"
											: "",
										i !== index &&
										answer !== undefined &&
										answer !== question.answer
											? "bg-rose-500/20 text-rose-700 dark:text-rose-300"
											: "",
									].join(" ")}
									onclick={() => jumpTo(question)}
								>
									{i + 1}
								</button>
							{/each}
						</div>
					</div>
				{/if}

				<div class="mb-5">
					<div class="flex items-start gap-2 mb-2">
						<span
							class="text-xs font-mono px-2 py-0.5 rounded bg-black/5 dark:bg-white/10 text-50 shrink-0"
						>
							{chapterLabel(current)}-{current.number}
						</span>
					</div>
					<p class="text-base md:text-lg leading-relaxed text-90 whitespace-pre-wrap">
						{current.stem}
					</p>
				</div>

				<div class="grid gap-2 mb-4">
					{#each OPTION_KEYS as key (key)}
						<button
							type="button"
							class={["option-btn", optionClass(key)].join(" ")}
							disabled={revealed}
							onclick={() => choose(key)}
						>
							<span class="option-key">{key}</span>
							<span class="flex-1 text-left whitespace-pre-wrap">
								{current.options[key]}
							</span>
							{#if revealed && key === current.answer}
								<span
									class="text-emerald-600 dark:text-emerald-400 text-sm shrink-0"
									>正确答案</span
								>
							{:else if revealed && key === selected}
								<span class="text-rose-600 dark:text-rose-400 text-sm shrink-0"
									>你的选择</span
								>
							{/if}
						</button>
					{/each}
				</div>

				{#if revealed}
					<div class="mb-4">
						<button
							type="button"
							class="btn-plain rounded-lg px-3 py-1.5 text-sm"
							onclick={() => (showExplanation = !showExplanation)}
						>
							{showExplanation ? "收起解析" : "查看解析"}
						</button>
						{#if showExplanation}
							<div
								class="mt-3 p-3 md:p-4 rounded-lg bg-black/[0.03] dark:bg-white/[0.05] text-sm leading-relaxed text-75"
							>
								<p class="mb-2">
									正确答案：<b
										class="text-emerald-600 dark:text-emerald-400"
										>{current.answer}</b
									>
									<span class="mx-3 text-30">|</span>
									你的选择：<b
										class={isCorrect(current, selected)
											? "text-emerald-600 dark:text-emerald-400"
											: "text-rose-600 dark:text-rose-400"}
										>{selected ?? "未作答"}</b
									>
								</p>
								<p class="whitespace-pre-wrap">{current.explanation}</p>
							</div>
						{/if}
					</div>
				{/if}

				<div
					class="mt-auto pt-3 flex items-center gap-2 border-t border-black/5 dark:border-white/10"
				>
					<button
						type="button"
						class="btn-plain rounded-lg px-3 py-2 text-sm disabled:opacity-40"
						disabled={index === 0}
						onclick={prev}
					>
						上一题
					</button>
					<span class="text-xs text-30 hidden md:inline">
						快捷键：A–D 作答 · E 解析 · ←/→ 切题
					</span>
					<button
						type="button"
						class="btn-regular rounded-lg px-4 py-2 text-sm ml-auto disabled:opacity-50"
						disabled={index === total - 1 && !poolComplete}
						onclick={next}
					>
						{index === total - 1 ? (poolComplete ? "查看本轮结果" : "已是最后一题") : "下一题"}
					</button>
				</div>
			{:else}
				<div
					class="flex-1 flex flex-col items-center justify-center gap-2 text-50 py-16"
				>
					<p>该模式没有题目，换个章节或模式试试。</p>
				</div>
			{/if}
		</div>
	</div>

	{#if summaryOpen}
		<div
			class="fixed inset-0 z-[100] flex items-center justify-center p-4 bg-black/40"
			role="dialog"
			aria-modal="true"
		>
			<div class="card-base w-full max-w-sm p-6 text-center">
				<h3 class="text-lg font-bold text-90 mb-1">本轮完成</h3>
				<p class="text-sm text-50 mb-4">
					{mode === "practice"
						? (chapterMap.get(chapterId)?.title ?? "")
						: mode === "random"
							? "随机抽题"
							: "错题本"}
				</p>
				<div class="flex justify-center gap-8 mb-5">
					<div>
						<div class="text-2xl font-bold text-[var(--primary)]">
							{pool.length}
						</div>
						<div class="text-xs text-50">本轮题数</div>
					</div>
					<div>
						<div class="text-2xl font-bold text-emerald-500">{correctInPool}</div>
						<div class="text-xs text-50">答对</div>
					</div>
					<div>
						<div class="text-2xl font-bold text-rose-500">
							{pool.length - correctInPool}
						</div>
						<div class="text-xs text-50">答错</div>
					</div>
				</div>
				<div class="flex gap-2 justify-center">
					<button
						type="button"
						class="btn-plain rounded-lg px-4 py-2 text-sm"
						onclick={() => {
							summaryOpen = false;
							index = 0;
							syncFromState();
						}}
					>
						再练一遍
					</button>
					<button
						type="button"
						class="btn-regular rounded-lg px-4 py-2 text-sm"
						onclick={() => (summaryOpen = false)}
					>
						关闭
					</button>
				</div>
			</div>
		</div>
	{/if}
</section>

<style>
	.mode-btn {
		border-radius: 0.5rem;
		padding: 0.5rem 0.75rem;
		font-size: 0.8125rem;
		transition:
			background-color 150ms,
			color 150ms;
		color: rgb(0 0 0 / 0.7);
		background: rgb(0 0 0 / 0.04);
	}
	.mode-btn:hover {
		background: var(--btn-plain-bg-hover);
	}
	.mode-btn.active {
		background: var(--primary);
		color: #fff;
	}
	:global(.dark) .mode-btn {
		color: rgb(255 255 255 / 0.75);
		background: rgb(255 255 255 / 0.06);
	}

	.chapter-btn {
		width: 100%;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.5rem;
		padding: 0.4rem 0.5rem;
		border-radius: 0.5rem;
		font-size: 0.8125rem;
		color: rgb(0 0 0 / 0.75);
		transition: background-color 150ms;
	}
	.chapter-btn:hover {
		background: var(--btn-plain-bg-hover);
	}
	.chapter-btn.active {
		background: color-mix(in srgb, var(--primary) 14%, transparent);
		color: var(--primary);
	}
	:global(.dark) .chapter-btn {
		color: rgb(255 255 255 / 0.75);
	}

	.option-btn {
		display: flex;
		align-items: flex-start;
		gap: 0.75rem;
		width: 100%;
		padding: 0.7rem 0.9rem;
		border-radius: 0.6rem;
		border: 1px solid rgb(0 0 0 / 0.08);
		background: rgb(0 0 0 / 0.02);
		text-align: left;
		line-height: 1.55;
		color: rgb(0 0 0 / 0.82);
		transition:
			border-color 150ms,
			background-color 150ms,
			opacity 150ms;
	}
	.option-btn:disabled {
		cursor: default;
	}
	:global(.dark) .option-btn {
		border-color: rgb(255 255 255 / 0.1);
		background: rgb(255 255 255 / 0.04);
		color: rgb(255 255 255 / 0.82);
	}

	.option-key {
		flex-shrink: 0;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 1.5rem;
		height: 1.5rem;
		border-radius: 0.4rem;
		font-size: 0.75rem;
		font-weight: 600;
		background: rgb(0 0 0 / 0.06);
	}
	:global(.dark) .option-key {
		background: rgb(255 255 255 / 0.1);
	}
</style>
