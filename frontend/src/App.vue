<script setup>
import {
	ref,
	onMounted,
	computed,
	onBeforeUnmount,
	nextTick,
	defineAsyncComponent,
	watch,
} from "vue";
import {
	FileText,
	Files,
	ArrowUpRight,
	Plus,
	Search,
	ArrowLeft,
	Check,
	ChevronLeft,
	ChevronRight,
	Download,
	Send,
	Settings,
	PenLine,
	ExternalLink,
	Trash2,
	RefreshCw,
	Menu,
	Moon,
	Sun,
	Circle,
	CircleCheck,
} from "@lucide/vue";
import documentsIcon from "./questflows/icons/documents.svg";
import signIcon from "./questflows/icons/sign.svg";
import { api, date, downloadUrl, upload } from "./api";
import { __ } from "./translation";
const PdfPage = defineAsyncComponent(() => import("./components/PdfPage.vue"));
import ActivitySummary from "./components/ActivitySummary.vue";
import TemplateOptions from "./components/TemplateOptions.vue";
import BrandLogo from "./components/BrandLogo.vue";
import { fieldTypes, repeatField, nextRequiredField, signingFieldComplete } from "./fields";
import InlineSigningField from "./components/InlineSigningField.vue";
import DocumentBuilder from "./components/DocumentBuilder.vue";
import PdfUploadDialog from "./components/PdfUploadDialog.vue";
import RecipientPanel from "./components/RecipientPanel.vue";
import EditorButton from "./components/EditorButton.vue";
import { documentVariables } from "./variables";
import EmailOptions from "./components/EmailOptions.vue";
import ContactPicker from "./components/ContactPicker.vue";
import SigningFieldDialog from "./components/SigningFieldDialog.vue";
import FinalSigningDialog from "./components/FinalSigningDialog.vue";
const theme = ref("light");
const newMenu = ref(false);
const uploadOpen = ref(false);
const uploadTemplate = ref(false);
const creatingTemplate = computed(() => route.value.endsWith("/new-template"));
const templateEditor = computed(() => creatingTemplate.value || !!editingTemplate.value);
async function createDocument(mode) {
	const template = isTemplate.value;
	uploadTemplate.value = template;
	newMenu.value = false;
	if (mode !== "build") {
		uploadOpen.value = true;
		return;
	}
	await go(root + (template ? "/new-template" : "/new"));
	builderOpen.value = mode === "build";
	composeTab.value = mode === "build" ? "Document" : "Settings";
	builderDirty.value = mode === "build";
}

const builderRef = ref(null);
const availableVariables = computed(() => documentVariables(builderData.value, form.value));
const composeTab = ref("Document"),
	builderOpen = ref(false),
	builderData = ref({
		layout: "flow",
		createdDate: new Date().toISOString().slice(0, 10),
		refNumber: crypto.randomUUID().slice(0, 8).toUpperCase(),
		pages: [{ blocks: [] }],
	}),
	builderDirty = ref(false);
function updateBuilder(data) {
	builderData.value = data;
	builderDirty.value = true;
}
async function renderBuilder() {
	await builderRef.value?.prepare();
	form.value.builder_json = JSON.stringify(builderData.value);
	if (
		(!builderOpen.value && !builderData.value.pages.some((p) => p.blocks.length)) ||
		(!builderDirty.value && form.value.source_pdf)
	)
		return;
	const result = await api("builder.render", {
		data: builderData.value,
		source_pdf: builderData.value.imported ? builderData.value.sourcePdf : undefined,
	});
	form.value.source_pdf = result.file_url;
	form.value.template = null;
	form.value.builder_json = JSON.stringify(builderData.value);
	pdfUrl.value = result.file_url;
	pages.value = builderData.value.pages.length;
	page.value = 1;
	builderDirty.value = false;
}
const previewOpen = ref(false),
	pdfPreview = ref(null);
watch(previewOpen, async (value) => {
	if (value) {
		await nextTick();
		pdfPreview.value?.showModal();
	}
});
async function previewDocument() {
	await renderBuilder();
	previewOpen.value = true;
}
function startBuilder() {
	builderOpen.value = true;
	composeTab.value = "Document";
	if (form.value.builder_json && !builderDirty.value) {
		try {
			builderData.value = JSON.parse(form.value.builder_json);
		} catch {
			builderData.value = {
				layout: "flow",
				createdDate: new Date().toISOString().slice(0, 10),
				refNumber: crypto.randomUUID().slice(0, 8).toUpperCase(),
				pages: [{ blocks: [] }],
			};
		}
	}
}

function setTheme(value) {
	theme.value = value;
	document.documentElement.dataset.theme = value;
	try {
		localStorage.setItem("open-esign-theme", value);
	} catch {}
}
try {
	setTheme(localStorage.getItem("open-esign-theme") || "light");
} catch {}
function repeatSelected() {
	run(async () => {
		fields.value.push(...repeatField(selected.value, pages.value, fields.value));
		flash(__("Field repeated across all pages."));
	});
}
const userInitial = (window.user?.[0] || "W").toUpperCase();
const root = "/nesscale-sign";
const route = ref(location.pathname),
	mobile = ref(false),
	rows = ref([]),
	templates = ref([]),
	filter = ref("All documents"),
	query = ref(""),
	offset = ref(0),
	loading = ref(false),
	busy = ref(false),
	error = ref(""),
	notice = ref(""),
	detail = ref(null),
	page = ref(1),
	pages = ref(1),
	stats = ref({ counts: {} }),
	settings = ref(null);
const demo = ref(false),
	signContext = ref(null),
	values = ref({}),
	signature = ref(null),
	consent = ref(false),
	declining = ref(false),
	reason = ref(""),
	selected = ref(null),
	fields = ref([]),
	pdfUrl = ref(""),
	draftId = ref(null);
const form = ref({
	title: __("New Document"),
	signers: [],
	routing_type: "Sequential",
	message: "",
	source_doctype: "",
	source_name: "",
});
const activeSigningField = ref(null);
const finalReviewOpen = ref(false);
function openFinalReview() {
	if (!requiredRemaining.value && signContext.value?.signer.can_sign)
		finalReviewOpen.value = true;
}
const reviewedFields = ref({});
const signatureTypes = ["Signature", "Initial", "Stamp"];
function fieldComplete(field) {
	return signingFieldComplete(field, values.value, reviewedFields.value, signature.value);
}
async function openSigningField(field) {
	finalReviewOpen.value = false;
	if (
		!signContext.value?.signer.can_sign ||
		!field.editable ||
		["Label", "Date Signed"].includes(field.field_type)
	)
		return;
	page.value = field.page;
	activeSigningField.value = field;
	await nextTick();
	document
		.getElementById("sign-field-" + field.field_key)
		?.scrollIntoView({ block: "center", behavior: "smooth" });
}
function continueSigning() {
	if (activeSigningField.value && !signatureTypes.includes(activeSigningField.value.field_type))
		document
			.getElementById("sign-field-" + activeSigningField.value.field_key)
			?.querySelector("button")
			?.click();
	else nextSigningField();
}
function nextSigningField() {
	const field = nextRequiredField(ownFields.value, fieldComplete);
	if (field) openSigningField(field);
	else openFinalReview();
}
async function applySigningField(result) {
	consent.value = false;
	if (signatureTypes.includes(result.field.field_type)) signature.value = result.signature;
	else {
		values.value[result.field.field_key] = result.value;
		reviewedFields.value[result.field.field_key] = true;
	}
	activeSigningField.value = null;
	await nextTick();
	if (requiredRemaining.value) nextSigningField();
	else openFinalReview();
}
let poll;
const isSigner = computed(() => route.value.startsWith("/sign/"));
const token = computed(() => decodeURIComponent(route.value.split("/")[2] || ""));
const view = computed(() => (isSigner.value ? "sign" : creatingTemplate.value ? "new" : route.value.split("/")[2] || "documents"));
const isPending = computed(() => view.value === "my-sign");
// a signer with no document to show (old link, or just declined) gets the message as the page
const signerMessage = computed(() =>
	isSigner.value && !loading.value && !signContext.value ? error.value || notice.value : "",
);
const isTemplate = computed(() => view.value === "templates");
const filteredStatus = computed(
	() =>
		({
			"Waiting for others": "Sent",
			Completed: "Completed",
			Drafts: "Draft",
			"In progress": "In Progress",
			Declined: "Declined",
			Expired: "Expired",
			Voided: "Voided",
		})[filter.value],
);
const ownFields = computed(() =>
	(signContext.value?.fields || []).filter(
		(f) => f.editable && !["Label", "Date Signed"].includes(f.field_type),
	),
);
const requiredTotal = computed(() => ownFields.value.filter((f) => f.required).length);
const requiredRemaining = computed(
	() => ownFields.value.filter((f) => f.required && !fieldComplete(f)).length,
);
function prefillContact(signer, contact) {
	signer.signer_name = contact.full_name;
	signer.signer_email = contact.email_id;
}
function goHome() {
	if (isSigner.value && window.user === "Guest" && !demo.value) location.assign(root);
	else go(root);
}
function go(path) {
	activeSigningField.value = null;
	if (path !== route.value) {
		signature.value = null;
		consent.value = false;
	}
	if (path === root || path === root + "/templates") {
		filter.value = "All documents";
		query.value = "";
		offset.value = 0;
	}
	history.pushState({}, "", path);
	route.value = path;
	mobile.value = false;
	return load();
}
function escapeMenu(e) {
	if (e.key === "Escape") mobile.value = false;
}
function pop() {
	route.value = location.pathname;
	load();
}
function flash(text) {
	notice.value = text;
}
async function run(fn) {
	busy.value = true;
	error.value = "";
	try {
		return await fn();
	} catch (e) {
		error.value = e.message;
	} finally {
		busy.value = false;
	}
}
async function load() {
	clearTimeout(poll);
	error.value = "";
	notice.value = "";
	loading.value = true;
	detail.value = null;
	signContext.value = null;
	page.value = 1;
	try {
		if (isSigner.value) {
			signContext.value = await api("signing.get_context", { token: token.value });
			reviewedFields.value = {};
			values.value = Object.fromEntries(
				signContext.value.fields.map((f) => [
					f.field_key,
					f.value ||
						(f.editable && f.field_type === "Name"
							? signContext.value.signer.name
							: f.editable && f.field_type === "Email"
								? signContext.value.signer.email
								: ""),
				]),
			);
			if (signContext.value.envelope.finalization_status === "Pending")
				poll = setTimeout(load, 3000);
		} else if (view.value === "document") {
			detail.value = await api("envelope.get_envelope", {
				name: decodeURIComponent(route.value.split("/")[3]),
			});
			pdfUrl.value = downloadUrl("envelope.preview_pdf", {
				name: detail.value.envelope.name,
			});
			if (detail.value.envelope.finalization_status === "Pending")
				poll = setTimeout(load, 3000);
		} else if (view.value === "new") {
			draftId.value = null;
			builderOpen.value = true;
			builderDirty.value = false;
			builderData.value = {
				layout: "flow",
				createdDate: new Date().toISOString().slice(0, 10),
				refNumber: crypto.randomUUID().slice(0, 8).toUpperCase(),
				pages: [{ blocks: [] }],
			};
			builderDirty.value = true;
			composeTab.value = "Document";
			editingTemplate.value = null;
			fields.value = [];
			pdfUrl.value = "";
			form.value = {
				title: creatingTemplate.value ? __("New Template") : __("New Document"),
				signers: [],
				routing_type: "Sequential",
				message: "",
			};
			templates.value = await api("template.list_templates", {
				status: "Active",
				page_length: 100,
			});
		} else if (isPending.value) rows.value = await api("envelope.my_pending_signatures");
		else if (view.value === "settings") settings.value = await api("settings.get_readiness");
		else {
			rows.value = await api(
				isTemplate.value ? "template.list_templates" : "envelope.list_envelopes",
				{
					status: filteredStatus.value,
					search: query.value,
					start: offset.value,
					page_length: 20,
				},
			);
			stats.value = await api("dashboard.get_stats");
		}
	} catch (e) {
		error.value = e.message;
	} finally {
		loading.value = false;
	}
}
async function search() {
	offset.value = 0;
	await load();
}
async function setFilter(f) {
	filter.value = f;
	await search();
}
function statusClass(status) {
	return (
		{
			Completed: "complete",
			Draft: "draft",
			Sent: "waiting",
			"In Progress": "waiting",
			Declined: "declined",
			Expired: "draft",
			Voided: "draft",
			Active: "complete",
		}[status] || "draft"
	);
}
async function acceptUpload(result) {
	await go(root + (uploadTemplate.value ? "/new-template" : "/new"));
	pdfUrl.value = result.file_url;
	form.value.source_pdf = result.file_url;
	form.value.title = result.title;
	builderData.value = {
		...builderData.value,
		imported: true,
		sourcePdf: result.file_url,
		pages: Array.from({ length: result.page_count }, () => ({ blocks: [] })),
	};
	builderOpen.value = false;
	builderDirty.value = false;
	pages.value = result.page_count;
	composeTab.value = "Document";
	uploadOpen.value = false;
}
async function pickFile(e) {
	await run(async () => {
		pdfUrl.value = await upload(e.target.files[0]);
		builderOpen.value = false;
		builderDirty.value = false;
		form.value.builder_json = null;
		composeTab.value = "Document";
		if (!form.value.title) form.value.title = e.target.files[0].name.replace(/\.pdf$/i, "");
		fields.value = [];
		delete form.value.template;
		form.value.source_pdf = pdfUrl.value;
		builderData.value = {
			...builderData.value,
			imported: true,
			sourcePdf: pdfUrl.value,
			pages: [{ blocks: [] }],
		};
	});
}
function addField(type) {
	const field = {
		field_key: crypto.randomUUID(),
		field_type: type,
		label: type,
		signer_role: form.value.signers[0]?.role_key || "",
		page: page.value,
		pos_x: 0.12,
		pos_y: 0.6,
		width: type === "Checkbox" ? 0.04 : 0.28,
		height: type === "Signature" ? 0.075 : 0.045,
		required: 1,
		font_size: 12,
	};
	fields.value.push(field);
	selected.value = field;
}
let drag = null;
function beginDrag(e, f) {
	if (e.button !== 0) return;
	selected.value = f;
	drag = {
		field: f,
		startX: e.clientX,
		startY: e.clientY,
		x: f.pos_x,
		y: f.pos_y,
		rect: e.currentTarget.parentElement.getBoundingClientRect(),
	};
	e.currentTarget.setPointerCapture(e.pointerId);
}
function moveDrag(e) {
	if (!drag) return;
	const f = drag.field;
	f.pos_x = Math.max(
		0,
		Math.min(1 - f.width, drag.x + (e.clientX - drag.startX) / drag.rect.width),
	);
	f.pos_y = Math.max(
		0,
		Math.min(1 - f.height, drag.y + (e.clientY - drag.startY) / drag.rect.height),
	);
}
function position(f) {
	return {
		left: f.pos_x * 100 + "%",
		top: f.pos_y * 100 + "%",
		width: f.width * 100 + "%",
		height: f.height * 100 + "%",
	};
}
async function saveDraft() {
	await renderBuilder();
	if (!pdfUrl.value) throw new Error(__("Upload a PDF or build a document to continue."));

	if (!form.value.title.trim()) throw new Error(__("Give this document a title."));
	const data = {
		...form.value,
		pdf_file: form.value.source_pdf || pdfUrl.value,
		signers: form.value.signers.filter((s) => s.signer_name || s.signer_email),
		fields: fields.value,
	};
	if (!draftId.value) {
		const d = await api(
			form.value.template ? "envelope.create_from_template" : "envelope.create_adhoc",
			form.value.template ? { template: form.value.template, data } : { data },
		);
		draftId.value = d.name;
		await api("envelope.save_envelope_fields", { name: d.name, fields: fields.value });
	} else {
		await api("envelope.update_envelope", { name: draftId.value, data });
		await api("envelope.save_envelope_fields", { name: draftId.value, fields: fields.value });
	}
	return draftId.value;
}
async function sendDraft() {
	await run(async () => {
		const name = await saveDraft();
		await api("envelope.send_envelope", { name });
		go(root + "/document/" + name);
	});
}
const editingTemplate = ref(null);
async function editTemplate(name) {
	await go(root + "/new");
	await useTemplate(name);
	editingTemplate.value = name;
}
async function templateAction(method, name) {
	await run(async () => {
		await api("template." + method, { name });
		await load();
	});
}
async function openTemplate(name) {
	await go(root + "/new");
	await useTemplate(name);
}
async function useTemplate(name) {
	await run(async () => {
		const t = await api("template.get_template", { name });
		const d = t.template;
		pdfUrl.value = downloadUrl("template.preview_pdf", { name });
		form.value = { ...form.value, ...d };
		form.value.title = d.title;
		form.value.source_pdf = d.pdf_file;
		form.value.signers = d.signer_roles.map((r, i) => ({
			...r,
			signer_name: "",
			signer_email: "",
			role_key: r.role_key,
			role_label: r.role_label,
			signing_order: r.signing_order || i + 1,
		}));
		fields.value = t.fields.map((f) => ({ ...f }));
		form.value.template = name;
		builderData.value = JSON.parse(d.builder_json || '{"pages":[{"blocks":[]}]}');
		builderDirty.value = false;
		builderOpen.value = !!d.builder_json && !builderData.value.imported;
		composeTab.value = "Document";
	});
}
async function saveTemplate() {
	await run(async () => {
		await renderBuilder();
		if (!pdfUrl.value || !fields.value.length)
			throw new Error(__("Create a document or upload a PDF, then add fields first."));
		const templateData = { ...form.value };
		const roles = form.value.signers.map((s) => ({
			...s,
			role_label: s.role_label || s.signer_name || __("Signer"),
			role_key: s.role_key,
			signing_order: s.signing_order,
		}));
		if (editingTemplate.value) {
			const name = editingTemplate.value;
			await api("template.update_template", { name, data: templateData });
			await api("template.set_template_pdf", {
				name,
				file_url: form.value.source_pdf || pdfUrl.value,
			});
			await api("template.save_template_roles", { name, roles });
			await api("template.save_template_fields", { name, fields: fields.value });
			await api("template.publish_template", { name });
			await go(root + "/templates");
			return;
		}
		const d = await api("template.create_template", {
			data: {
				...templateData,
				title: form.value.title,
				pdf_file: form.value.source_pdf || pdfUrl.value,
				signers: form.value.signers.filter((s) => s.signer_name || s.signer_email),
				signer_roles: form.value.signers.map((s) => ({
					...s,
					role_label: s.role_label || s.signer_name || __("Signer"),
					role_key: s.role_key,
					signing_order: s.signing_order,
				})),
			},
		});
		await api("template.save_template_fields", { name: d.name, fields: fields.value });
		await api("template.publish_template", { name: d.name });
		go(root + "/templates");
	});
}
async function action(method, args = {}, text = __("Saved")) {
	await run(async () => {
		await api(method, { name: detail.value.envelope.name, ...args });
		await load();
		flash(text);
	});
}
async function sign() {
	await run(async () => {
		await api("signing.submit", {
			token: token.value,
			values: values.value,
			signature: signature.value,
			consent: consent.value,
		});
		finalReviewOpen.value = false;
		await load();
		const url = signContext.value?.envelope.completion_redirect_url;
		if (
			url &&
			/^https:\/\//.test(url) &&
			signContext.value.envelope.completion_redirect_target !== "New tab"
		)
			location.assign(url);
	});
}
async function decline() {
	await run(async () => {
		await api("signing.decline", { token: token.value, reason: reason.value });
		signContext.value = null;
		flash(__("You declined this document. The sender will be notified."));
	});
}
async function reviseUnsigned() {
	await run(async () => {
		const result = await api("envelope.revise_unsigned", { name: detail.value.envelope.name });
		await go(root + "/document/" + result.name);
		await load();
		editDraft();
		flash(
			__("An editable revision is ready. Previous signing links are inactive; send again when ready."),
		);
	});
}
function editDraft() {
	builderOpen.value = false;
	builderDirty.value = false;
	composeTab.value = "Document";
	const d = detail.value;
	history.pushState({}, "", root + "/new");
	route.value = root + "/new";
	draftId.value = d.envelope.name;
	const reference = JSON.parse(d.envelope.metadata_json || "{}");
	form.value = {
		...d.envelope,
		source_doctype: reference.ref_doctype || "",
		source_name: reference.ref_name || "",
	};
	fields.value = d.fields.map((f) => ({ ...f }));
	pdfUrl.value = d.envelope.source_pdf;
	builderOpen.value =
		!!d.envelope.builder_json && !JSON.parse(d.envelope.builder_json || "{}").imported;
	builderData.value = JSON.parse(d.envelope.builder_json || '{"pages":[{"blocks":[]}]}');
	if (!form.value.signers.length)
		form.value.signers = [{ role_key: "signer-1", signer_name: "", signer_email: "" }];
}
onMounted(async () => {
	window.addEventListener("popstate", pop);
	window.addEventListener("keydown", escapeMenu);
	// the standalone demo has no Frappe session; a real site has no /demo/config to ask for
	if (!window.csrf_token) try {
		const r = await fetch("/demo/config");
		if (r.ok) {
			const d = await r.json();
			demo.value = d.demo === true;
		}
	} catch {}
	await load();
});
onBeforeUnmount(() => {
	window.removeEventListener("popstate", pop);
	window.removeEventListener("keydown", escapeMenu);
	clearTimeout(poll);
});
</script>
<template>
	<PdfUploadDialog
		v-if="uploadOpen"
		@close="uploadOpen = false"
		@uploaded="run(() => acceptUpload($event))"
	/>
	<div v-if="demo" class="preview-banner">
		{{ __("Local design preview · fictional documents · no email is sent") }}
		<a href="/sign/demo-signer" @click.prevent="go('/sign/demo-signer')"
			>{{ __("Try signing") }} <ArrowUpRight :size="13"
		/></a>
	</div>
	<div :class="['app', { 'signer-app': isSigner, 'composer-app': view === 'new' }]">
		<button
			v-if="mobile && !isSigner"
			class="nav-backdrop"
			:aria-label="__('Close navigation')"
			@click="mobile = false"
		/>
		<aside v-if="!isSigner && view !== 'new'" :class="['sidebar', { open: mobile }]">
			<BrandLogo @home="goHome" />
			<button class="text-button mobile-menu" @click="mobile = false">
				{{ __("Close navigation") }}
			</button>
			<p class="nav-label">{{ __("Workspace") }}</p>
			<nav :aria-label="__('Main navigation')">
				<a
					:class="{ active: ['documents', 'document', 'new'].includes(view) }"
					:href="root"
					@click.prevent="go(root)"
					><FileText :size="18" /> {{ __("Documents") }}</a
				><a
					:class="{ active: isTemplate }"
					:href="root + '/templates'"
					@click.prevent="
						filter = 'All documents';
						go(root + '/templates');
					"
					><Files :size="18" /> {{ __("Templates") }}</a
				><a
					:class="{ active: view === 'settings' }"
					:href="root + '/settings'"
					@click.prevent="go(root + '/settings')"
					><Settings :size="18" /> {{ __("Settings") }}</a
				><a
					:class="{ active: isPending }"
					:href="root + '/my-sign'"
					@click.prevent="go(root + '/my-sign')"
					><PenLine :size="18" /> {{ __("Awaiting my signature") }}</a
				>
			</nav>
			<div class="sidebar-bottom">
				<button @click="setTheme(theme === 'dark' ? 'light' : 'dark')">
					<component :is="theme === 'dark' ? Sun : Moon" :size="17" />
					{{ theme === "dark" ? __("Light appearance") : __("Dark appearance") }}
				</button>
				<a href="/desk"><ArrowUpRight :size="16" /> {{ __("Back to ERPNext") }}</a
				><a
					href="https://github.com/joscasjac/nesscale_sign"
					target="_blank"
					rel="noopener"
					><ExternalLink :size="16" /> {{ __("Source & documentation") }}</a
				>
				<div class="workspace-id">
					<span class="avatar">{{ demo ? "D" : userInitial }}</span
					><span
						>{{ demo ? __("Demo workspace") : __("Your workspace")
						}}<small>Open E-Sign ERPNext</small></span
					>
				</div>
			</div>
		</aside>
		<main>
			<header v-if="view !== 'new'" class="topbar">
				<button
					v-if="!isSigner"
					class="icon-button mobile-menu"
					:aria-label="__('Open navigation')"
					:aria-expanded="mobile"
					@click="mobile = !mobile"
				>
					<Menu :size="20" /></button
				><BrandLogo v-if="isSigner" compact @home="goHome" /><BrandLogo
					v-else
					class="mobile-menu"
					compact
					@home="goHome"
				/><button
					v-if="isSigner"
					class="icon-button"
					:aria-label="theme === 'dark' ? __('Light appearance') : __('Dark appearance')"
					:title="theme === 'dark' ? __('Light appearance') : __('Dark appearance')"
					@click="setTheme(theme === 'dark' ? 'light' : 'dark')"
				>
					<component :is="theme === 'dark' ? Sun : Moon" :size="18" />
				</button>
			</header>
			<div v-if="error && !signerMessage" role="alert" class="error global-message">
				{{ error }} <button class="text-button" @click="load">{{ __("Reload") }}</button>
			</div>
			<div v-if="notice && !signerMessage" role="status" class="notice global-message">{{ notice }}</div>
			<div v-if="loading" class="loading-state" role="status">{{ __("Loading your workspace…") }}</div>
			<template v-else>
				<section
					v-if="view === 'documents' || isTemplate || isPending"
					class="register content"
				>
					<div class="page-title">
						<div>
							<h1>
								{{
									isTemplate
										? __("Templates")
										: isPending
											? __("Awaiting my signature")
											: __("Documents")
								}}
							</h1>
							<p>
								{{
									isTemplate
										? __("Start with a document you use again and again.")
										: __("Every agreement, from first send to final signature.")
								}}
							</p>
						</div>
						<div class="new-document-menu" @keydown.esc="newMenu = false">
							<button
								class="primary"
								:aria-expanded="newMenu"
								@click="newMenu = !newMenu"
							>
								<Plus :size="17" />
								{{ isTemplate ? __("Create template") : __("New document") }}
							</button>
							<div v-if="newMenu" class="new-document-options">
								<button @click="createDocument('build')">
									<FileText :size="22" /><span
										><strong>{{ isTemplate ? __("Create a template") : __("Create a document") }}</strong
										><small
											>{{ __("Build a proposal or contract from scratch") }}</small
										></span
									></button
								><button @click="createDocument('upload')">
									<Files :size="22" /><span
										><strong>{{ __("Upload an existing PDF") }}</strong
										><small
											>{{ __("Add signing fields to your own document") }}</small
										></span
									>
								</button>
							</div>
						</div>
					</div>
					<div v-if="!isTemplate && !isPending" class="summary-line">
						<span
							><i class="dot waiting" />
							{{ __("{0} waiting for signatures", [stats.in_flight || 0]) }}</span
						><span
							><i class="dot complete" />
							{{ __("{0} completed", [stats.completed || 0]) }}</span
						><span>{{ __("{0} drafts", [stats.counts?.Draft || 0]) }}</span>
					</div>
					<ActivitySummary v-if="!isTemplate && !isPending" :stats="stats" />
					<div v-if="!isPending" class="register-tools">
						<div class="tabs" :aria-label="__('Document status')">
							<button
								v-for="f in isTemplate
									? ['All documents']
									: [
											'All documents',
											'Waiting for others',
											'In progress',
											'Completed',
											'Drafts',
											'Declined',
											'Expired',
											'Voided',
										]"
								:key="f"
								:class="{ active: filter === f }"
								@click="setFilter(f)"
							>
								{{ isTemplate ? __("All templates") : __(f) }}
							</button>
						</div>
						<form class="search" @submit.prevent="search">
							<Search :size="16" /><input
								v-model="query"
								:placeholder="isTemplate ? __('Search templates') : __('Search documents')"
								:aria-label="isTemplate ? __('Search templates') : __('Search documents')"
							/><button class="sr-only">{{ __("Search") }}</button>
						</form>
					</div>
					<div class="table-wrap">
						<table>
							<thead>
								<tr>
									<th>{{ isTemplate ? __("Template name") : __("Document name") }}</th>
									<th>{{ __("Status") }}</th>
									<th>{{ isTemplate ? __("Pages") : __("Sent by") }}</th>
									<th>{{ __("Last updated") }}</th>
									<th><span class="sr-only">{{ __("Open document") }}</span></th>
								</tr>
							</thead>
							<tbody>
								<tr v-for="r in rows" :key="r.name">
									<td>
										<a
											class="document-link"
											:href="root + '/document/' + r.name"
											@click.prevent="
												isTemplate
													? openTemplate(r.name)
													: go(
															isPending
																? '/sign/' +
																		encodeURIComponent(r.token)
																: root + '/document/' + r.name,
														)
											"
											><span class="file-icon"><FileText :size="21" /></span
											><span
												>{{ r.title }}<small>{{ r.name }}</small></span
											></a
										>
									</td>
									<td>
										<span :class="['status', statusClass(r.status)]"
											><i />{{ __(r.status) }}</span
										>
									</td>
									<td>{{ isTemplate ? r.page_count : r.sender_name || "—" }}</td>
									<td>{{ date(r.modified) }}</td>
									<td>
										<div v-if="isTemplate" class="template-actions">
											<button @click="editTemplate(r.name)">{{ __("Edit") }}</button
											><button
												@click="
													templateAction('duplicate_template', r.name)
												"
											>
												{{ __("Duplicate") }}</button
											><button
												v-if="r.status !== 'Archived'"
												@click="templateAction('archive_template', r.name)"
											>
												{{ __("Archive") }}
											</button>
										</div>
										<button
											class="icon-button"
											:aria-label="__('Open {0}', [r.title])"
											@click="
												isTemplate
													? openTemplate(r.name)
													: go(
															isPending
																? '/sign/' +
																		encodeURIComponent(r.token)
																: root + '/document/' + r.name,
														)
											"
										>
											<ArrowUpRight :size="18" />
										</button>
									</td>
								</tr>
							</tbody>
						</table>
						<div v-if="!rows.length" class="empty">
							<img class="empty-icon" :src="isPending ? signIcon : documentsIcon" alt="" />
							<h2>
								{{
									query
										? __("No matching documents")
										: isTemplate
											? __("Your reusable documents belong here")
											: __("Ready for your first signature")
								}}
							</h2>
							<p>
								{{
									query
										? __("Try another title or clear your filters.")
										: __("Upload an existing PDF and choose who needs to sign.")
								}}
							</p>
							<button @click="query ? ((query = ''), search()) : createDocument('build')">
								{{ query ? __("Clear search") : __("Add a document") }}
							</button>
						</div>
					</div>
					<footer v-if="!isPending" class="table-footer">
						<span
							>{{
								isTemplate
									? __("{0} templates", [rows.length ? `${offset + 1}–${offset + rows.length}` : "0"])
									: __("{0} documents", [rows.length ? `${offset + 1}–${offset + rows.length}` : "0"])
							}}</span
						>
						<div>
							<button
								class="icon-button"
								:disabled="offset === 0"
								:aria-label="__('Previous page')"
								@click="
									offset -= 20;
									load();
								"
							>
								<ChevronLeft :size="16" /></button
							><button
								class="icon-button"
								:disabled="rows.length < 20"
								:aria-label="__('Next page')"
								@click="
									offset += 20;
									load();
								"
							>
								<ChevronRight :size="16" />
							</button>
						</div>
					</footer>
					<div class="quiet-note">
						<span>{{ __("A clear record, at every step.") }}</span>
						{{ __("Signed copies and completion records stay with your documents.") }}
					</div>
				</section>
				<section v-else-if="view === 'document' && detail" class="content">
					<button class="text-button back" @click="go(root)">
						<ArrowLeft :size="15" /> {{ __("Documents") }}
					</button>
					<div class="page-title">
						<div>
							<h1>{{ detail.envelope.title }}</h1>
							<p>
								{{ detail.envelope.name }} ·
								{{ __("{0} signing", [__(detail.envelope.routing_type)]) }}
							</p>
						</div>
						<span :class="['status', statusClass(detail.envelope.status)]"
							><i />{{ __(detail.envelope.status) }}</span
						>
					</div>
					<div class="document-actions">
						<button
							v-if="
								['Sent', 'In Progress'].includes(detail.envelope.status) &&
								!detail.envelope.signers.some((s) => s.status === 'Signed')
							"
							:disabled="busy"
							@click="reviseUnsigned"
						>
							{{ __("Edit unsigned document") }}
						</button>
						<template v-if="detail.envelope.status === 'Draft'"
							><button @click="editDraft">{{ __("Edit document") }}</button
							><button
								class="primary"
								:disabled="busy"
								@click="action('envelope.send_envelope', {}, __('Document sent'))"
							>
								<Send :size="15" /> {{ __("Send for signature") }}
							</button></template
						><template
							v-else-if="['Sent', 'In Progress'].includes(detail.envelope.status)"
							><button
								:disabled="busy"
								@click="action('envelope.remind_envelope', {}, __('Reminder queued'))"
							>
								{{ __("Send reminder") }}</button
							><button :disabled="busy" @click="declining = !declining">
								{{ __("Void document") }}
							</button></template
						><template v-if="detail.envelope.status === 'Completed'"
							><a
								class="button primary"
								:href="
									downloadUrl('envelope.download_signed', {
										name: detail.envelope.name,
									})
								"
								><Download :size="15" /> {{ __("Signed PDF") }}</a
							><a
								class="button"
								:href="
									downloadUrl('envelope.download_certificate', {
										name: detail.envelope.name,
									})
								"
								>{{ __("Completion record") }}</a
							></template
						>
					</div>
					<form
						v-if="declining"
						class="inline-form"
						@submit.prevent="
							action('envelope.void_envelope', { reason }, __('Document voided'));
							declining = false;
						"
					>
						<label>{{ __("Reason for voiding") }}<input v-model="reason" required /></label
						><button :disabled="busy">{{ __("Confirm void") }}</button
						><button type="button" @click="declining = false">{{ __("Cancel") }}</button>
					</form>
					<div v-if="detail.envelope.finalization_status === 'Pending'" class="notice">
						{{ __("All signatures received. Preparing the completed PDF…") }}
					</div>
					<div v-if="detail.envelope.finalization_status === 'Failed'" class="error">
						{{ detail.envelope.finalization_error
						}}<button
							:disabled="busy"
							@click="action('envelope.retry_completion', {}, __('Completion queued'))"
						>
							{{ __("Retry completion") }}
						</button>
					</div>
					<div class="document-layout">
						<div class="document-stage">
							<div class="page-control">
								<span>{{ __("Document preview") }}</span>
								<div>
									<button
										class="icon-button"
										:aria-label="__('Previous PDF page')"
										:disabled="page <= 1"
										@click="page--"
									>
										<ChevronLeft :size="16" /></button
									>{{ page }} / {{ pages
									}}<button
										class="icon-button"
										:aria-label="__('Next PDF page')"
										:disabled="page >= pages"
										@click="page++"
									>
										<ChevronRight :size="16" />
									</button>
								</div>
							</div>
							<PdfPage :url="pdfUrl" :page="page" @loaded="pages = $event" />
						</div>
						<aside class="detail-panel">
							<h2>{{ __("Recipients") }}</h2>
							<div
								v-for="(s, i) in detail.envelope.signers"
								:key="s.name"
								class="recipient"
							>
								<span class="avatar">{{ i + 1 }}</span>
								<div>
									<strong>{{ s.signer_name }}</strong
									><small>{{ s.signer_email }}</small
									><span
										:class="[
											'status',
											{ Signed: 'complete', Declined: 'declined', Pending: 'draft' }[
												s.status
											] || 'waiting',
										]"
										><i />{{ __(s.status) }}</span
									>
								</div>
							</div>
							<h2>{{ __("Activity") }}</h2>
							<ol class="timeline">
								<li v-for="event in detail.audit" :key="event.name">
									<strong>{{ __(event.action) }}</strong
									><small
										>{{
											event.signer_name || event.signer_email || __("Workspace")
										}}
										· {{ date(event.timestamp) }}</small
									>
								</li>
							</ol>
							<div class="integrity-note">
								<h3>{{ __("Document integrity") }}</h3>
								<p>
									{{
										detail.envelope.seal_status === "Sealed"
											? __("A certificate-based PDF seal was applied. Validate its certificate trust in your PDF reader.")
											: __("Certificate-based PDF sealing is not configured.")
									}}
								</p>
								<small v-if="detail.envelope.source_sha256"
									>{{ __("Original fingerprint recorded at send time.") }}</small
								>
							</div>
						</aside>
					</div>
				</section>
				<section v-else-if="view === 'new'" class="content compose">
					<div class="page-title composer-heading">
						<button class="text-button" @click="go(root)">
							<ArrowLeft :size="16" /> {{ __("Back") }}
						</button>
						<label class="composer-title"
							><span class="sr-only">{{ __("Document title") }}</span
							><input
								v-model="form.title"
								maxlength="140"
								:placeholder="__('New document')"
						/></label>
						<div class="button-group">
							<EditorButton
								:label="__('Preview PDF')"
								icon="Eye"
								:disabled="busy || (!builderOpen && !pdfUrl)"
								@click="run(previewDocument)"
							/>
							<button
								v-if="templateEditor"
								class="primary"
								:disabled="busy"
								@click="saveTemplate"
							>
								{{ __("Save and publish template") }}</button
							><button
								v-if="!templateEditor"
								:disabled="busy"
								@click="
									run(async () => {
										await saveDraft();
										flash(__('Draft saved'));
									})
								"
							>
								{{ __("Save draft") }}</button
							><button
								class="primary"
								:disabled="busy || (!builderOpen && !pdfUrl)"
								@click="sendDraft"
								v-if="!templateEditor"
							>
								<Send :size="16" /> {{ __("Send for signature") }}
							</button>
						</div>
					</div>
					<DocumentBuilder
						ref="builderRef"
						:variables="availableVariables"
						@update:active-panel="composeTab = $event"
						:model-value="builderData"
						:fields="fields"
						:recipients="form.signers"
						:active-panel="composeTab"
						:background-url="builderOpen ? '' : builderData.sourcePdf || pdfUrl"
						@update:fields="fields = $event"
						@update:model-value="updateBuilder"
						@preview="run(previewDocument)"
						@page-count="pages = $event"
					>
						<template #panel>
							<div v-show="composeTab === 'Settings'">
								<h2>{{ __("Document settings") }}</h2>
								<EmailOptions v-model="form" :variables="availableVariables" />
								<details class="settings-disclosure">
									<summary>{{ __("Document source") }}</summary>
									<label class="upload-control"
										><FileText :size="19" />
										{{ pdfUrl ? __("Replace PDF") : __("Upload a PDF")
										}}<input
											type="file"
											accept="application/pdf"
											@change="pickFile"
											:disabled="busy" /></label
									><small>{{ __("PDF · up to 15 MB · 100 pages") }}</small
									><label v-if="templates.length"
										>{{ __("Or use a template") }}<select
											@change="useTemplate($event.target.value)"
										>
											<option value="">{{ __("Choose a template") }}</option>
											<option v-for="t in templates" :value="t.name">
												{{ t.title }}
											</option>
										</select></label
									>
								</details>
							</div>
							<RecipientPanel
								:fields="fields"
								v-if="composeTab === 'Recipients'"
								v-model="form"
								:primary="builderData.primaryRecipient"
								@update:primary="
									updateBuilder({ ...builderData, primaryRecipient: $event })
								"
							/>
							<div v-show="composeTab === 'Settings'">
								<details class="settings-disclosure">
									<summary>{{ __("Link to an ERPNext record") }}</summary>
									<label
										>{{ __("ERPNext document type (optional)") }}<input
											v-model="form.source_doctype"
											:placeholder="__('For example, Sales Order')" /></label
									><label
										>{{ __("Document name") }}<input
											v-model="form.source_name"
											:placeholder="__('For example, {0}', ['SAL-ORD-2026-00001'])"
									/></label>
								</details>
								<label
									>{{ __("Expires on (optional)") }}<input
										type="datetime-local"
										v-model="form.expires_on" /></label
								><label
									>{{ __("Signing page message") }}<textarea
										v-model="form.message"
										rows="3"
										:placeholder="__('A short note about this document')"
									/></label
								><button
									:disabled="busy || (!builderOpen && !pdfUrl)"
									@click="saveTemplate"
								>
									{{
										editingTemplate
											? __("Save and publish template")
											: __("Save as reusable template")
									}}
								</button>
								<TemplateOptions :form="form" />
							</div>
						</template>
					</DocumentBuilder>
					<dialog
						ref="pdfPreview"
						@cancel.prevent="previewOpen = false"
						v-if="previewOpen"
						class="pdf-preview-overlay"
						role="dialog"
						aria-modal="true"
						:aria-label="__('PDF preview')"
					>
						<div class="preview-heading">
							<h2>{{ __("PDF preview") }}</h2>
							<button @click="previewOpen = false">{{ __("Back to editor") }}</button>
						</div>
						<PdfPage :url="pdfUrl" :page="page" @loaded="pages = $event" />
						<div class="button-group">
							<button :disabled="page <= 1" @click="page--">{{ __("Previous page") }}</button
							><span>{{ page }} / {{ pages }}</span
							><button :disabled="page >= pages" @click="page++">{{ __("Next page") }}</button>
						</div>
					</dialog>
				</section>
				<section v-else-if="view === 'settings' && settings" class="content settings">
					<div class="page-title">
						<div>
							<h1>{{ __("Workspace settings") }}</h1>
							<p>{{ __("A dependable setup for every document you send.") }}</p>
						</div>
					</div>
					<div class="settings-row">
						<div>
							<h2>{{ __("Email delivery") }}</h2>
							<p>
								{{ __("Invitations and reminders use your Frappe outgoing email account.") }}
							</p>
						</div>
						<span
							:class="['status', settings.email_configured ? 'complete' : 'waiting']"
							><i />{{ settings.email_configured ? __("Configured") : __("Needs setup") }}</span
						><a class="button" href="/desk/email-account"
							>{{ __("Manage email") }} <ArrowUpRight :size="14"
						/></a>
					</div>
					<div class="settings-row">
						<div>
							<h2>{{ __("PDF sealing") }}</h2>
							<p>
								{{ __("Apply a certificate-based seal to completed PDFs and completion records.") }}
							</p>
							<small>{{
								settings.seal_configured
									? __("Certificate configured; trust is determined by the validating PDF reader.")
									: __("Signing works without a seal, but the PDFs are not cryptographically signed.")
							}}</small>
						</div>
						<span
							:class="['status', settings.seal_configured ? 'complete' : 'waiting']"
							><i />{{ settings.seal_configured ? __("Configured") : __("Not configured") }}</span
						><a
							class="button"
							href="https://github.com/joscasjac/nesscale_sign/blob/codex/open-esign/docs/SECURITY.md"
							target="_blank"
							rel="noopener"
							>{{ __("Setup guide") }} <ArrowUpRight :size="14"
						/></a>
					</div>
					<div class="settings-row">
						<div>
							<h2>{{ __("Templates & ERP automation") }}</h2>
							<p>
								{{ __("Configure document triggers, field mappings and email templates in Desk.") }}
							</p>
						</div>
						<a class="button" href="/desk/ns-template"
							>{{ __("Open template settings") }} <ArrowUpRight :size="14"
						/></a>
					</div>
					<div class="settings-row">
						<div>
							<h2>{{ __("Organizations & reminder policies") }}</h2>
							<p>
								{{ __("Manage sender identities, reminder intervals, expiry defaults and organization settings.") }}
							</p>
						</div>
						<a class="button" href="/desk/ns-organization"
							>{{ __("Manage organizations") }} <ArrowUpRight :size="14"
						/></a>
					</div>
					<div class="settings-row">
						<div>
							<h2>{{ __("Email templates") }}</h2>
							<p>
								{{ __("Edit the invitations, reminders and completion emails used by the signing workflow.") }}
							</p>
						</div>
						<a class="button" href="/desk/email-template">{{ __("Edit email templates") }} <ArrowUpRight :size="14" /></a>
					</div>
					<div class="settings-row">
						<div>
							<h2>{{ __("Application settings") }}</h2>
							<p>
								{{ __("Default organization, support address, sender address and public signing URL.") }}
							</p>
						</div>
						<a class="button" href="/desk/ns-settings"
							>{{ __("Open application settings") }} <ArrowUpRight :size="14"
						/></a>
					</div>
					<div class="settings-row">
						<div>
							<h2>{{ __("Open source") }}</h2>
							<p>
								{{ __("Open E-Sign ERPNext builds on Nesscale Sign by Nesscale Solutions.") }}
							</p>
							<small
								>{{ __("AGPL-3.0 · Full source for this fork is publicly available.") }}</small
							>
						</div>
						<a
							class="button"
							href="https://github.com/joscasjac/nesscale_sign"
							target="_blank"
							rel="noopener"
							>{{ __("View source") }} <ExternalLink :size="14"
						/></a>
					</div>
				</section>
				<section
					v-else-if="signerMessage"
					class="empty signer-empty"
					:role="error ? 'alert' : 'status'"
				>
					<img class="empty-icon" :src="signIcon" alt="" />
					<h2>{{ signerMessage }}</h2>
					<button v-if="error" @click="load">{{ __("Reload") }}</button>
				</section>
				<section v-else-if="isSigner && signContext" class="sign-content">
					<FinalSigningDialog
						:open="finalReviewOpen"
						v-model:consent="consent"
						:consent-text="signContext.consent_text"
						:busy="busy"
						:error="error"
						@close="finalReviewOpen = false"
						@submit="sign"
					/>
					<SigningFieldDialog
						:field="
							activeSigningField &&
							signatureTypes.includes(activeSigningField.field_type)
								? activeSigningField
								: null
						"
						:value="activeSigningField ? values[activeSigningField.field_key] : ''"
						:signature="signature"
						:signer-name="signContext.signer.name"
						:signer-email="signContext.signer.email"
						@close="activeSigningField = null"
						@save="applySigningField"
					/>
					<div class="page-title">
						<div>
							<h1>{{ signContext.envelope.title }}</h1>
							<p>
								{{ __("{0} has shared a document with you", [signContext.envelope.sender_name]) }}
							</p>
							<p
								v-if="signContext.envelope.message || signContext.signer.can_sign"
								class="sign-message"
							>
								{{
									signContext.envelope.message ||
									__("Please review the document before signing.")
								}}
							</p>
						</div>
					</div>
					<div
						v-if="signContext.envelope.status === 'Completed'"
						class="completed-banner"
					>
						<Check />
						<div>
							<h2>{{ __("All signed. You’re done.") }}</h2>
							<a
								v-if="signContext.envelope.completion_redirect_url"
								:href="signContext.envelope.completion_redirect_url"
								:target="
									signContext.envelope.completion_redirect_target === 'New tab'
										? '_blank'
										: '_self'
								"
								rel="noopener noreferrer"
								class="button"
								>{{ __("Continue") }}</a
							>
							<p>{{ __("A copy is ready for your records.") }}</p>
						</div>
						<a
							class="button primary"
							:href="downloadUrl('signing.download_completed', { token })"
							><Download :size="16" /> {{ __("Download PDF") }}</a
						>
						<a
							class="button"
							:href="downloadUrl('signing.download_certificate', { token })"
							>{{ __("Completion certificate") }}</a
						>
					</div>
					<div
						v-else-if="signContext.signer.status === 'Signed'"
						class="completed-banner"
						role="status"
					>
						<Check />
						<div>
							<h2>{{ __("Your signature is saved.") }}</h2>
							<p>
								{{
									signContext.envelope.finalization_status === "Pending"
										? __("We’re preparing the final document.")
										: __("You’ll receive a copy when everyone has signed.")
								}}
							</p>
						</div>
						<a
							v-if="signContext.envelope.completion_redirect_url"
							:href="signContext.envelope.completion_redirect_url"
							:target="
								signContext.envelope.completion_redirect_target === 'New tab'
									? '_blank'
									: '_self'
							"
							rel="noopener noreferrer"
							class="button"
							>{{ __("Continue") }}</a
						>
					</div>
					<div class="sign-layout">
						<div class="document-stage">
							<div class="page-control">
								<a :href="signContext.pdf_url" target="_blank" rel="noopener"
									>{{ __("Open original PDF") }} <ArrowUpRight :size="12"
								/></a>
								<div>
									<button
										class="icon-button"
										:disabled="page <= 1"
										:aria-label="__('Previous PDF page')"
										@click="page--"
									>
										<ChevronLeft :size="16" /></button
									>{{ page }} / {{ pages
									}}<button
										class="icon-button"
										:disabled="page >= pages"
										:aria-label="__('Next PDF page')"
										@click="page++"
									>
										<ChevronRight :size="16" />
									</button>
								</div>
							</div>
							<PdfPage
								:url="signContext.pdf_url"
								:page="page"
								@loaded="pages = $event"
							>
								<template
									v-for="f in signContext.fields.filter((f) => f.page === page)"
									:key="f.field_key"
								>
									<InlineSigningField
										v-if="
											f.editable &&
											signContext.signer.can_sign &&
											!['Label', 'Date Signed', ...signatureTypes].includes(
												f.field_type,
											)
										"
										:id="'sign-field-' + f.field_key"
										:field="f"
										:value="values[f.field_key]"
										:active="activeSigningField?.field_key === f.field_key"
										:complete="fieldComplete(f)"
										:style="position(f)"
										@activate="activeSigningField = f"
										@edit="
											values[f.field_key] = $event;
											reviewedFields[f.field_key] = false;
										"
										@save="applySigningField({ field: f, value: $event })"
									/>
									<button
										v-else-if="
											f.editable &&
											signContext.signer.can_sign &&
											!['Label', 'Date Signed'].includes(f.field_type)
										"
										type="button"
										:class="[
											'placed-field',
											'sign-click-field',
											{ 'field-complete': fieldComplete(f) },
										]"
										:style="position(f)"
										:aria-label="
											fieldComplete(f)
												? __('Edit {0}', [f.label || __(f.field_type)])
												: __('Complete {0}', [f.label || __(f.field_type)])
										"
										@click="openSigningField(f)"
									>
										<img
											v-if="
												signatureTypes.includes(f.field_type) && signature
											"
											:src="signature.image"
											:alt="__('Your adopted signature')"
										/>
										<span v-else>{{
											values[f.field_key] ||
											(signatureTypes.includes(f.field_type)
												? __("Click to sign")
												: f.label || __(f.field_type))
										}}</span>
									</button>
									<span
										v-else
										class="placed-field sign-preview-field"
										:style="position(f)"
										>{{ values[f.field_key] || f.value || f.label }}</span
									>
								</template>
							</PdfPage>
						</div>
						<aside class="sign-panel">
							<h2>{{ __("Your details") }}</h2>
							<p class="muted">
								{{ __("Signing as {0}", [signContext.signer.name]) }}<br />{{
									signContext.signer.email
								}}
							</p>
							<form v-if="signContext.signer.can_sign" @submit.prevent="sign">
								<p class="sign-instruction">
									{{ __("Click a highlighted field on the document, or start here. We’ll guide you through each required field.") }}
								</p>
								<p v-if="!requiredRemaining" class="notice">
									{{ __("All required fields are complete. Review the document, then confirm your consent to finish.") }}
								</p>
								<div class="sign-next">
									<p role="status" class="sign-progress">
										{{
											__("{0} of {1} required fields complete", [
												requiredTotal - requiredRemaining,
												requiredTotal,
											])
										}}
										<span class="sign-progress-bar" aria-hidden="true"
											><i
												:style="{
													width:
														(requiredTotal
															? (1 - requiredRemaining / requiredTotal) * 100
															: 100) + '%',
												}"
										/></span>
									</p>
									<button
										type="button"
										class="qf-btn primary go full"
										v-if="requiredRemaining"
										@click="continueSigning"
									>
										{{
											ownFields.some(fieldComplete)
												? __("Next required field")
												: __("Start signing")
										}}
									</button>
									<button
										type="button"
										v-else
										class="qf-btn primary go full"
										@click="openFinalReview"
									>
										{{ __("Review and finish") }}
									</button>
								</div>
								<ol class="sign-field-list">
									<li v-for="f in ownFields" :key="f.field_key">
										<button
											type="button"
											:class="{ done: fieldComplete(f) }"
											@click="openSigningField(f)"
										>
											<component
												:is="fieldComplete(f) ? CircleCheck : Circle"
												:size="18"
												:aria-label="fieldComplete(f) ? __('Completed') : undefined"
												:aria-hidden="!fieldComplete(f)"
											/>
											<span>{{ f.label || __(f.field_type) }}</span
											><small
												>{{ f.required ? __("Page {0}", [f.page]) : __("Page {0} · Optional", [f.page]) }}</small
											>
										</button>
									</li>
								</ol>
								<p class="sign-footnote">
									{{
										requiredRemaining
											? requiredRemaining === 1
												? __("1 required field remaining")
												: __("{0} required fields remaining", [requiredRemaining])
											: __("Your completed copy will be available after everyone signs.")
									}}
								</p>
								<button
									type="button"
									class="text-button"
									@click="declining = !declining"
								>
									{{ __("Decline to sign") }}
								</button>
							</form>
							<p v-else-if="signContext.signer.status !== 'Signed'" class="muted">
								{{ __("You’ll be notified when it’s your turn to sign.") }}
							</p>
							<form v-if="declining" class="decline-form" @submit.prevent="decline">
								<label
									>{{ __("Reason (optional)") }}<textarea v-model="reason" rows="3" /></label
								><button :disabled="busy">{{ __("Confirm decline") }}</button
								><button type="button" @click="declining = false">{{ __("Cancel") }}</button>
							</form>
						</aside>
					</div>
					<footer class="sign-footer">
						{{ __("Powered by Open E-Sign ERPNext") }}
						<a
							href="https://github.com/joscasjac/nesscale_sign"
							target="_blank"
							rel="noopener"
							>{{ __("Open-source software") }}</a
						>
					</footer>
				</section>
			</template>
		</main>
	</div>
</template>
