<template>
  <CardPanel :title="t('Signatures')" :total="total" :empty="t('Nothing to sign')">
    <template #icon>
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8Z" />
        <path d="M14 2v6h6" />
        <path d="m9 15 2 2 4-4" />
      </svg>
    </template>

    <template v-for="group in groups">
      <div :key="group.key + '-label'" class="signatures-panel__group">
        <span>{{ group.label }}</span>
        <span>{{ group.docs.length }}</span>
      </div>
      <div
        v-for="doc in group.docs"
        :key="group.key + '-' + doc.id"
        class="signatures-panel__row"
        :title="tooltip(doc, group.key)"
      >
        <span class="signatures-panel__main">
          <span class="signatures-panel__title">{{ doc.fileName }}</span>
          <span v-if="subline(doc, group.key)" class="signatures-panel__sub">{{ subline(doc, group.key) }}</span>
        </span>
        <span class="iz-badge signatures-panel__status" :class="group.badge">{{ status(doc, group.key) }}</span>
      </div>
    </template>
  </CardPanel>
</template>

<script>
import CardPanel from "./CardPanel.vue";
import { t, n, locale } from "../../lib/l10n.mjs";

export default {
  name: "SignaturesPanel",
  components: { CardPanel },
  props: {
    // Neither feed has a reliable task or project link, so CardsView passes
    // them unfiltered: a project filter must never hide a document to sign.
    signatures: { type: Array, default: function () { return []; } },
    documents: { type: Array, default: function () { return []; } },
  },
  computed: {
    total: function () { return this.signatures.length + this.documents.length; },
    groups: function () {
      var waiting = this.documents.filter(function (doc) { return doc.status !== 0; });
      var drafts = this.documents.filter(function (doc) { return doc.status === 0; });
      return [
        { key: "mine", label: t("Awaiting you"), badge: "iz-badge--warning", docs: this.signatures },
        { key: "waiting", label: t("Waiting on others"), badge: "iz-badge--cat-5", docs: waiting },
        { key: "draft", label: t("Not sent yet"), badge: "iz-badge--muted", docs: drafts },
      ].filter(function (group) { return group.docs.length > 0; });
    },
  },
  methods: {
    subline: function (doc, kind) {
      if (kind === "mine") return this.requestedLabel(doc);
      var parts = [];
      if (doc.projectName) parts.push(doc.projectName);
      if (kind === "waiting" && doc.daysWaiting != null) parts.push(n("%n day", "%n days", doc.daysWaiting));
      return parts.join(" · ");
    },
    status: function (doc, kind) {
      if (kind === "mine") return t("Sign");
      if (kind === "draft") return t("Draft");
      var signers = doc.signers || [];
      var signed = signers.filter(function (signer) { return !!signer.signed; }).length;
      return signed + "/" + signers.length;
    },
    // A fifth-width card has no room for a badge per signer, so who has and
    // hasn't signed is on hover; the file name leads because it truncates.
    tooltip: function (doc, kind) {
      var lines = [doc.fileName];
      if (kind === "waiting") {
        (doc.signers || []).forEach(function (signer) {
          lines.push(signer.signed ? t("{name} · Signed", { name: signer.name }) : signer.name + " · " + t("Pending"));
        });
      }
      return lines.join("\n");
    },
    requestedLabel: function (doc) {
      var date = doc.createdAt ? new Date(doc.createdAt) : null;
      var day = date && !isNaN(date.getTime())
        ? date.toLocaleDateString(locale(), { day: "numeric", month: "short" })
        : "";
      if (doc.requestedBy && day) return t("Requested by {name} · {date}", { name: doc.requestedBy, date: day });
      if (doc.requestedBy) return t("Requested by {name}", { name: doc.requestedBy });
      return day;
    },
  },
};
</script>

<style scoped>
/* Rows and labels must not shrink: the body is a column flex container and
   would otherwise crush them once the list overflows (see TasksPanel.vue). */
.signatures-panel__group {
  flex-shrink: 0;
  display: flex;
  justify-content: space-between;
  padding: 8px 6px 2px;
  font-size: var(--iz-fs-micro);
  font-weight: 700;
  color: var(--color-text-muted);
}
.signatures-panel__group:first-child { padding-top: 0; }
.signatures-panel__row {
  flex-shrink: 0;
  display: flex;
  align-items: flex-start;
  gap: 8px;
  padding: 4px 6px;
  border-radius: var(--radius-sm);
}
.signatures-panel__row:hover { background: var(--bg-subtle); }
.signatures-panel__main {
  display: flex;
  flex-direction: column;
  min-width: 0;
  flex: 1;
}
.signatures-panel__title {
  font-size: 12px;
  font-weight: 600;
  line-height: 1.3;
  color: var(--color-text-primary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.signatures-panel__sub {
  font-size: 11px;
  line-height: 1.25;
  color: var(--color-text-secondary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.signatures-panel__status {
  flex-shrink: 0;
  margin-top: 1px;
  font-variant-numeric: tabular-nums;
}
</style>
