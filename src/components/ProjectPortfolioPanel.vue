<template>
  <section class="portfolio iz-panel iz-panel--list">
    <h3 class="portfolio__heading">
      <button
        type="button"
        class="portfolio__toggle"
        :aria-expanded="String(!collapsed)"
        :aria-controls="'portfolio-body-' + _uid"
        @click="toggle"
      >
        <span class="portfolio__toggle-title iz-panel__title">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <rect x="3" y="4" width="18" height="16" rx="2" />
            <path d="M8 2v4M16 2v4M3 9h18" />
          </svg>
          {{ t('Project portfolio - Initiation phase') }}
        </span>
        <span class="portfolio__toggle-meta">{{ t('{n} projects', { n: trackedProjects }) }}</span>
        <svg class="portfolio__chevron" :class="{ 'portfolio__chevron--open': !collapsed }" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <polyline points="6 9 12 15 18 9" />
        </svg>
      </button>
    </h3>

    <div v-show="!collapsed" :id="'portfolio-body-' + _uid" class="portfolio__body">
      <div class="portfolio__mode-nav">
        <div class="portfolio__segmented" role="group" :aria-label="t('Portfolio view mode')">
          <button
            type="button"
            class="portfolio__segment"
            :class="{ 'portfolio__segment--active': viewMode === 'summary' }"
            :aria-pressed="String(viewMode === 'summary')"
            @click="viewMode = 'summary'"
          >
            {{ t('Summary') }}
          </button>
          <button
            type="button"
            class="portfolio__segment"
            :class="{ 'portfolio__segment--active': viewMode === 'table' }"
            :aria-pressed="String(viewMode === 'table')"
            @click="viewMode = 'table'"
          >
            {{ t('Table view') }}
          </button>
          <button
            v-if="viewMode === 'detail'"
            type="button"
            class="portfolio__segment portfolio__segment--active"
            aria-pressed="true"
          >
            {{ t('Timeline: {name}', { name: selectedDetailProject ? selectedDetailProject.name : t('Project') }) }}
          </button>
        </div>
      </div>

      <ProjectDetailPlanning
        v-if="viewMode === 'detail'"
        :project="selectedDetailProject"
        :organization-id="organizationId"
        :is-admin="false"
        @back="viewMode = 'table'"
      />

      <ProjectPortfolioTableView
        v-else-if="viewMode === 'table'"
        :organization-id="organizationId"
        :initial-filter="tableInitialFilter"
        :week-start="displayedWeekStart"
        :scope="scope"
        :team-id="teamId"
        :teams="teams"
        @change-scope="onChangeScope"
        @move-period="movePeriod"
        @reset-period="resetPeriod"
        @select-date="selectDate"
        @select-project="onOpenDetailPlanning"
      />

      <div v-else class="portfolio__summary-view">
        <div class="portfolio__toolbar iz-card iz-card--flat" :aria-label="t('Portfolio filters')">
          <div class="portfolio__segmented" role="group" :aria-label="t('Portfolio scope')">
            <button
              type="button"
              class="portfolio__segment"
              :class="{ 'portfolio__segment--active': scope === 'mine' }"
              :aria-pressed="String(scope === 'mine')"
              @click="onChangeScope({ scope: 'mine', teamId: teamId })"
            >
              {{ t('My projects') }}
            </button>
            <button
              v-if="teams.length"
              type="button"
              class="portfolio__segment"
              :class="{ 'portfolio__segment--active': scope === 'team' }"
              :aria-pressed="String(scope === 'team')"
              @click="onChangeScope({ scope: 'team', teamId: teamId || teams[0].id })"
            >
              {{ t('My team') }}
            </button>
          </div>

          <div class="portfolio__period-stepper" :title="t('Period controls the weekly workload strip below; click the date to jump to a specific week')">
            <button type="button" class="portfolio__segment portfolio__segment--icon" :aria-label="t('Previous 6 weeks')" :title="t('Previous 6 weeks')" @click="movePeriod(-42)">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <polyline points="15 18 9 12 15 6" />
              </svg>
            </button>
            <button
              type="button"
              class="portfolio__period-display portfolio__period-display--clickable"
              :title="t('Click to jump to a specific date')"
              :aria-label="t('Current period: {period}. Click to pick a specific date.', { period: periodLabel })"
              @click="openDatePicker"
            >
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
                <rect x="3" y="4" width="18" height="17" rx="2" />
                <path d="M8 2v4M16 2v4M3 9h18" />
              </svg>
              <span>{{ periodLabel }}</span>
              <input
                ref="periodDatePicker"
                type="date"
                class="portfolio__date-input-hidden"
                :value="displayedWeekStart"
                aria-hidden="true"
                tabindex="-1"
                @change="onDatePicked"
                @click.stop
              />
            </button>
            <button type="button" class="portfolio__segment portfolio__segment--icon" :aria-label="t('Next 6 weeks')" :title="t('Next 6 weeks')" @click="movePeriod(42)">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <polyline points="9 18 15 12 9 6" />
              </svg>
            </button>
            <button type="button" class="portfolio__segment" :title="t('Reset to current 6 weeks')" @click="resetPeriod">{{ t('Current') }}</button>
          </div>

          <div class="portfolio__capacity">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2" /><circle cx="9" cy="7" r="4" /><path d="M23 21v-2a4 4 0 0 0-3-3.87" /><path d="M16 3.13a4 4 0 0 1 0 7.75" /></svg>
            <div class="portfolio__capacity-controls">
              <select
                v-if="scope === 'team' && teams.length > 1"
                class="iz-select"
                :aria-label="t('Team')"
                :value="teamId"
                @change="onChangeScope({ scope: 'team', teamId: Number($event.target.value) })"
              >
                <option v-for="team in teams" :key="team.id" :value="team.id">{{ team.name }}</option>
              </select>
              <small v-else>{{ scopeLabel }}</small>
            </div>
          </div>
        </div>

        <div class="portfolio__kpis iz-stat-grid">
          <article
            v-for="metric in metrics"
            :key="metric.filter"
            class="iz-kpi portfolio-kpi portfolio-kpi--clickable"
            :title="t('View in table')"
            tabindex="0"
            role="button"
            :aria-label="t('{label}: {value}. View in table.', { label: metric.label, value: metric.value })"
            @click="openTableView(metric.filter)"
            @keydown="onDrilldownKeydown($event, metric.filter)"
          >
            <div class="portfolio-kpi__icon" :class="metric.tone">
              <svg v-if="metric.icon === 'folder'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M3 6h6l2 2h10v10a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z" /></svg>
              <svg v-else-if="metric.icon === 'check'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><circle cx="12" cy="12" r="9" /><path d="m8 12 3 3 5-6" /></svg>
              <svg v-else-if="metric.icon === 'alert'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M10.3 3.5 2.4 18a2 2 0 0 0 1.8 3h15.6a2 2 0 0 0 1.8-3L13.7 3.5a2 2 0 0 0-3.4 0z" /><path d="M12 9v4M12 17h.01" /></svg>
              <span v-else class="portfolio-kpi__ring" />
            </div>
            <div class="portfolio-kpi__copy">
              <strong class="portfolio-kpi__value">{{ metric.value }}</strong>
              <span class="portfolio-kpi__label">{{ metric.label }}</span>
              <small>{{ metric.note }}</small>
              <div v-if="metric.filter === 'all' && projectStatusBreakdown.length" class="portfolio-kpi__status-breakdown">
                <span
                  v-for="item in projectStatusBreakdown"
                  :key="item.key"
                  class="portfolio-kpi__status-item"
                  :title="t('{label}: {count}', { label: item.label, count: item.count })"
                >
                  <span class="portfolio-kpi__status-dot" :class="'portfolio-kpi__status-dot--' + item.tone" aria-hidden="true" />
                  <strong class="portfolio-kpi__status-count">{{ item.count }}</strong>
                  <span class="portfolio-kpi__status-label">{{ item.label }}</span>
                </span>
              </div>
            </div>
            <svg class="portfolio__row-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><polyline points="9 18 15 12 9 6" /></svg>
          </article>
        </div>

        <div class="portfolio__overview-grid">
          <section class="iz-card portfolio__status-card">
            <header class="iz-panel__header">
              <h4 class="iz-panel__title">{{ t('Process status - Initiation phase of active projects') }}</h4>
            </header>
            <div class="portfolio__status-content">
              <div v-if="portfolioLoading" class="portfolio__status-state iz-empty">{{ t('Loading project progress...') }}</div>
              <div v-else-if="portfolioError" class="portfolio__status-state iz-error">
                <span>{{ portfolioError }}</span>
                <button type="button" class="iz-btn iz-btn--danger-quiet iz-btn--sm" @click="fetchPortfolio">{{ t('Retry') }}</button>
              </div>
              <div v-else class="portfolio__donut" :style="donutStyle" role="img" :aria-label="t('{n} projects across five progress categories', { n: trackedProjects })">
                <span><strong>{{ trackedProjects }}</strong><small>{{ t('projects') }}</small></span>
              </div>
              <div v-if="!portfolioLoading && !portfolioError" class="portfolio__legend">
                <div class="portfolio__legend-header" aria-hidden="true">
                  <span class="portfolio__legend-th-progression">{{ t('Progression') }}</span>
                  <span class="portfolio__legend-th-count" :title="t('Total projects in this stage')">{{ t('Projects') }}</span>
                  <span class="portfolio__legend-th-share" :title="t('Share of portfolio')">{{ t('Share') }}</span>
                  <span class="portfolio__legend-th-arrow"></span>
                </div>
                <div
                  v-for="status in displayStatuses"
                  :key="status.key"
                  class="portfolio__legend-row portfolio__legend-row--clickable"
                  :title="t('Filter table by this status')"
                  tabindex="0"
                  role="button"
                  :aria-label="t('Filter table by {status}, {n} projects', { status: status.label, n: status.count })"
                  @click="openTableView(status.key)"
                  @keydown="onDrilldownKeydown($event, status.key)"
                >
                  <span class="portfolio__legend-dot" :class="status.tone" />
                  <strong>{{ status.label }}</strong>
                  <span v-if="status.badge" class="iz-badge" :class="status.badgeClass">{{ status.badge }}</span>
                  <strong class="portfolio__legend-count">{{ status.count }}</strong>
                  <span class="portfolio__legend-percent">{{ status.percent }}</span>
                  <svg class="portfolio__row-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><polyline points="9 18 15 12 9 6" /></svg>
                </div>
              </div>
            </div>
            <p v-if="untrackedProjectCount && !portfolioLoading && !portfolioError" class="portfolio__untracked">
              {{ n('%n project could not be linked to an active Deck board.', '%n projects could not be linked to an active Deck board.', untrackedProjectCount) }}
            </p>
          </section>

          <section class="iz-card portfolio__gaps-card">
            <header class="iz-panel__header">
              <h4 class="iz-panel__title portfolio__danger-title">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M10.3 3.5 2.4 18a2 2 0 0 0 1.8 3h15.6a2 2 0 0 0 1.8-3L13.7 3.5a2 2 0 0 0-3.4 0z" /><path d="M12 9v4M12 17h.01" /></svg>
                {{ t('Open planning gaps ({n})', { n: planningGaps.length }) }}
              </h4>
              <button type="button" class="portfolio__link portfolio__link-btn" @click="openTableView('all')">{{ t('View all projects') }}</button>
            </header>
            <div class="portfolio__gap-list">
              <div v-if="capacityLoading" class="portfolio__status-state iz-empty">{{ t('Loading capacity...') }}</div>
              <div v-else-if="capacityError" class="portfolio__status-state iz-error">
                <span>{{ capacityError }}</span>
                <button type="button" class="iz-btn iz-btn--danger-quiet iz-btn--sm" @click="fetchCapacity">{{ t('Retry') }}</button>
              </div>
              <div v-else-if="!planningGaps.length" class="portfolio__status-state iz-empty">{{ t('No open planning gaps.') }}</div>
              <div
                v-else
                v-for="gap in planningGaps"
                :key="gap.id"
                class="iz-row iz-row--card portfolio__gap-row portfolio__gap-row--clickable"
                :title="t('View gap details')"
                tabindex="0"
                role="button"
                :aria-label="t('View gap details: {name}', { name: gap.name })"
                @click="selectedGap = gap"
                @keydown="onGapKeydown($event, gap)"
              >
                <svg class="portfolio__pin" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 2a7 7 0 0 0-7 7c0 5.3 7 13 7 13s7-7.7 7-13a7 7 0 0 0-7-7zm0 9.5A2.5 2.5 0 1 1 12 6a2.5 2.5 0 0 1 0 5.5z" /></svg>
                <span class="portfolio__gap-copy"><strong>{{ gap.name }}</strong><small>{{ gap.note }}</small></span>
                <strong>{{ gap.duration }}</strong>
                <span class="iz-badge iz-badge--danger">{{ gap.type === 'internal' ? t('Initiation cards') : t('Between projects') }}</span>
                <svg class="portfolio__row-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><polyline points="9 18 15 12 9 6" /></svg>
              </div>
            </div>
            <PlanningGapDetails v-if="selectedGap" :gap="selectedGap" @close="selectedGap = null" @open-project="openGapProject" />
            <details v-if="scheduleIssues.length" class="portfolio__schedule-issues">
              <summary>{{ t('Schedule issues ({n})', { n: scheduleIssues.length }) }}</summary>
              <p v-for="issue in scheduleIssues" :key="issue.id">{{ t('{project}: {note}', { project: issue.projectName, note: issue.note }) }}</p>
            </details>
          </section>
        </div>

        <section class="iz-card portfolio__workload">
          <header class="iz-panel__header portfolio__workload-header">
            <h4 class="iz-panel__title" :title="t('Projects count from their actual start until handover')">{{ t('Weekly execution load') }}</h4>
            <span v-if="capacity" class="portfolio__capacity-note">{{ capacityNote }}</span>
          </header>
          <div v-if="capacityLoading" class="portfolio__status-state iz-empty">{{ t('Loading capacity...') }}</div>
          <div v-else-if="capacityError" class="portfolio__status-state iz-error">{{ capacityError }}</div>
          <div v-else-if="!weeks.length" class="portfolio__status-state iz-empty">{{ t('No capacity data available.') }}</div>
          <div v-else class="portfolio__weeks">
            <article v-for="week in weeks" :key="week.label" class="iz-card iz-card--flat portfolio-week">
              <header><strong>{{ week.label }}</strong><small>{{ t('{start} - {end}', { start: formatDate(week.start), end: formatDate(week.end) }) }}</small></header>
              <div v-for="item in week.items" :key="item.key" class="portfolio-week__row">
                <span class="portfolio__legend-dot" :class="item.tone" />
                <span>{{ item.label }}</span>
                <strong>{{ item.value }}</strong>
              </div>
              <div class="portfolio-week__total"><span class="portfolio__legend-dot tone-neutral" /><strong>{{ t('Total active') }}</strong><strong>{{ week.totalActive }}</strong></div>
              <div class="portfolio-week__capacity" :class="capacityClass(week)">
                <strong>{{ capacityStatus(week) }}</strong>
                <span>{{ capacityDetail(week) }}</span>
              </div>
            </article>
          </div>
          <PeopleLoadGrid
            v-if="capacity && !capacityLoading && !capacityError"
            :people="capacity.people || []"
            :weeks="capacity.weeks || []"
            :projects="capacity.projects || []"
            :overload-warnings="capacity.overloadWarnings || []"
            :max-per-person="maxPerPerson"
            :show-teams="false"
          />
          <details v-if="toSchedule.length" class="portfolio__schedule-issues">
            <summary>{{ t('To schedule: no actual start yet ({n})', { n: toSchedule.length }) }}</summary>
            <p v-for="project in toSchedule" :key="project.id">{{ project.name }}<template v-if="project.desiredStartDate"> {{ t('· desired {date}', { date: formatDate(project.desiredStartDate) }) }}</template></p>
          </details>
        </section>
      </div>
    </div>
  </section>
</template>

<script>
import axios from "@nextcloud/axios";
import { generateUrl } from "@nextcloud/router";
import ProjectPortfolioTableView from "./ProjectPortfolioTableView.vue";
import ProjectDetailPlanning from "./ProjectDetailPlanning.vue";
import PlanningGapDetails from "./PlanningGapDetails.vue";
import PeopleLoadGrid from "./PeopleLoadGrid.vue";
import { t, n, locale } from "../lib/l10n.mjs";

export default {
  name: "ProjectPortfolioPanel",
  components: {
    ProjectPortfolioTableView,
    ProjectDetailPlanning,
    PlanningGapDetails,
    PeopleLoadGrid,
  },
  props: {
    organizationId: { type: Number, default: null },
    refreshRevision: { type: Number, default: 0 },
  },
  data: function () {
    return {
      collapsed: true,
      viewMode: "summary",
      tableInitialFilter: "all",
      selectedDetailProject: null,
      selectedGap: null,
      portfolio: null,
      portfolioLoading: false,
      portfolioError: null,
      // "mine" or "team"; team scope needs teamId, one of the teams below.
      scope: "mine",
      teamId: null,
      teams: [],
      displayedWeekStart: null,
      capacity: null,
      capacityLoading: false,
      capacityError: null,
      capacityRequestId: 0,
      portfolioRequestId: 0,
    };
  },
  computed: {
    metrics: function () {
      var completionAvailable = this.portfolio !== null && !this.portfolioError;
      var capacityAvailable = this.capacity !== null && !this.capacityError;
      return [
        {
          value: completionAvailable ? Number(this.portfolio.totalProjects || 0) : "—",
          label: t("Total projects"),
          note: t("Within selected period"),
          icon: "folder",
          tone: "tone-accent",
          filter: "all",
        },
        {
          value: completionAvailable ? this.completionBucketCount("75-99") : "—",
          label: t("Upcoming (75 - 99%)"),
          note: t("Desired week visible up to 99%"),
          icon: "progress",
          tone: "tone-warning",
          filter: "75-99",
        },
        {
          value: completionAvailable ? this.completionBucketCount("100") : "—",
          label: t("100% ready for handover"),
          note: t("Actual target week is leading"),
          icon: "check",
          tone: "tone-success",
          filter: "100",
        },
        {
          value: capacityAvailable ? this.planningGaps.length : "—",
          label: t("Open planning gaps"),
          note: t("In selected period"),
          icon: "alert",
          tone: "tone-danger",
          filter: "gaps",
        },
      ];
    },
    projectStatusBreakdown: function () {
      var counts = (this.portfolio && this.portfolio.statusCounts) || null;
      if (!counts) {
        return [];
      }
      return [
        { key: "active", label: t("Active"), count: Number(counts.active || 0), tone: "active" },
        { key: "waiting", label: t("Waiting on customer"), count: Number(counts.waiting || 0), tone: "waiting" },
        { key: "on_hold", label: t("On hold"), count: Number(counts.on_hold || 0), tone: "on-hold" },
        { key: "done", label: t("Done"), count: Number(counts.done || 0), tone: "done" },
        { key: "archived", label: t("Archived"), count: Number(counts.archived || 0), tone: "archived" },
      ];
    },
    weeks: function () {
      return ((this.capacity && this.capacity.weeks) || []).map(function (week) {
        return { ...week, items: [
          { key: "starting", label: t("Starting"), value: week.starting, tone: "tone-cat-1" },
          { key: "ongoing", label: t("Ongoing"), value: week.continuing, tone: "tone-accent" },
          { key: "ending", label: t("Ending"), value: week.ending, tone: "tone-cat-4" },
        ] };
      });
    },
    planningGaps: function () { return (this.capacity && this.capacity.planningGaps) || []; },
    scheduleIssues: function () { return (this.capacity && this.capacity.scheduleIssues) || []; },
    toSchedule: function () { return (this.capacity && this.capacity.toSchedule) || []; },
    maxPerPerson: function () { return (this.capacity && this.capacity.maxProjectsPerMember) || 2; },
    capacityNote: function () {
      if (!this.capacity || !this.capacity.scope) return "";
      var scope = this.capacity.scope;
      var limit = t("max {n} projects per person", { n: this.maxPerPerson });
      if (scope.type === "team" && scope.team) {
        return t("{team}: {people}, {limit}", { team: scope.team.name, people: this.peopleCount(scope.team.memberCount), limit: limit });
      }
      if (scope.type === "mine") {
        return t("My load across {teams}, {limit}", { teams: this.teamCount((this.capacity.teams || []).length), limit: limit });
      }
      return t("{people} in {teams}, {limit}", { people: this.peopleCount((this.capacity.people || []).length), teams: this.teamCount((this.capacity.teams || []).length), limit: limit });
    },
    periodLabel: function () {
      if (!this.capacity || !this.capacity.period) return t("Capacity");
      var start = this.parseDate(this.capacity.period.weekStart);
      var end = new Date(start.getTime());
      end.setUTCDate(end.getUTCDate() + 41);
      return t("{start} - {end} (6 weeks)", { start: this.isoYearWeek(start), end: this.isoYearWeek(end) });
    },
    displayStatuses: function () {
      var tones = ["tone-neutral", "tone-cat-1", "tone-accent", "tone-warning", "tone-success"];
      return ((this.portfolio && this.portfolio.buckets) || []).map(function (bucket, index) {
        var badge = null;
        var badgeClass = null;
        if (index === 3) {
          badge = t("Almost ready");
          badgeClass = "iz-badge--warning";
        } else if (index === 4) {
          badge = t("Ready for handover");
          badgeClass = "iz-badge--success";
        }
        return {
          ...bucket,
          tone: tones[index],
          percent: t("{pct}%", { pct: bucket.percent.toLocaleString(locale(), { maximumFractionDigits: 1 }) }),
          badge: badge,
          badgeClass: badgeClass,
        };
      });
    },
    scopeLabel: function () {
      if (this.scope !== "team") return t("My teams");
      var teamId = this.teamId;
      var team = this.teams.find(function (item) { return item.id === teamId; });
      return team ? team.name : t("My team");
    },
    trackedProjects: function () {
      return (this.portfolio && this.portfolio.trackedProjects) || 0;
    },
    untrackedProjectCount: function () {
      return (this.portfolio && this.portfolio.untrackedProjects && this.portfolio.untrackedProjects.length) || 0;
    },
    donutStyle: function () {
      var buckets = (this.portfolio && this.portfolio.buckets) || [];
      if (!buckets.length || !this.trackedProjects) return { background: "var(--iz-surface-inset)" };

      var colors = ["var(--iz-text-muted)", "var(--iz-cat-1)", "var(--iz-accent)", "var(--iz-warning)", "var(--iz-success)"];
      var start = 0;
      var stops = buckets.map(function (bucket, index) {
        var end = start + Number(bucket.percent || 0);
        var stop = colors[index] + " " + start + "% " + end + "%";
        start = end;
        return stop;
      });
      return { background: "conic-gradient(" + stops.join(", ") + ")" };
    },
  },
  watch: {
    refreshRevision: function () {
      if (!this.collapsed) this.refreshPortfolio();
    },
  },
  methods: {
    scopeParams: function () {
      var params = { scope: this.scope, organizationId: this.organizationId };
      if (this.scope === "team") params.teamId = this.teamId;
      return params;
    },
    onChangeScope: function (change) {
      if (change.scope === this.scope && change.teamId === this.teamId) return;
      this.scope = change.scope;
      this.teamId = change.teamId;
      this.refreshPortfolio();
    },
    onOpenDetailPlanning: function (project) {
      this.selectedDetailProject = project;
      this.viewMode = "detail";
    },
    openGapProject: async function (project) {
      // Gap anchors carry only id and name; the timeline needs the full table
      // row. Completed projects are not in the table and open with what we have.
      var row = null;
      try {
        var params = { ...this.scopeParams(), weekStart: this.displayedWeekStart };
        var response = await axios.get(generateUrl("/apps/projectcreatoraio/api/v1/portfolio/table"), { params: params });
        row = (response.data.projects || []).find(function (p) { return Number(p.id) === Number(project.id); }) || null;
      } catch (e) {
        row = null;
      }
      this.onOpenDetailPlanning(row || project);
    },
    onGapKeydown: function (event, gap) {
      if (event.key === "Enter" || event.key === " ") {
        event.preventDefault();
        this.selectedGap = gap;
      }
    },
    openTableView: function (filter) {
      this.tableInitialFilter = filter || "all";
      this.viewMode = "table";
    },
    completionBucketCount: function (key) {
      var bucket = ((this.portfolio && this.portfolio.buckets) || []).find(function (item) {
        return item.key === key;
      });
      return bucket ? Number(bucket.count || 0) : 0;
    },
    toggle: function () {
      this.collapsed = !this.collapsed;
      if (!this.collapsed) {
        this.refreshPortfolio();
      }
    },
    fetchPortfolio: async function () {
      if (!this.organizationId) return;
      var requestId = ++this.portfolioRequestId;
      this.portfolioLoading = true;
      this.portfolioError = null;
      try {
        var response = await axios.get(generateUrl("/apps/projectcreatoraio/api/v1/portfolio/completion"), { params: this.scopeParams() });
        if (requestId !== this.portfolioRequestId) return;
        this.portfolio = response.data;
      } catch (error) {
        if (requestId !== this.portfolioRequestId) return;
        this.portfolioError = error && error.response && error.response.status === 403
          ? t("You do not have access to this project data.")
          : t("Project progress could not be loaded.");
      } finally {
        if (requestId === this.portfolioRequestId) this.portfolioLoading = false;
      }
    },
    parseDate: function (value) {
      var parts = String(value).split("-").map(Number);
      return new Date(Date.UTC(parts[0], parts[1] - 1, parts[2]));
    },
    dateOnly: function (date) { return date.toISOString().slice(0, 10); },
    formatDate: function (value) {
      return this.parseDate(value).toLocaleDateString(locale(), { day: "numeric", month: "short", timeZone: "UTC" });
    },
    formatNumber: function (value) { return Number(value || 0).toLocaleString(locale(), { maximumFractionDigits: 2 }); },
    isoWeek: function (date) {
      var d = new Date(date.getTime());
      d.setUTCDate(d.getUTCDate() + 4 - (d.getUTCDay() || 7));
      var yearStart = new Date(Date.UTC(d.getUTCFullYear(), 0, 1));
      return Math.ceil((((d - yearStart) / 86400000) + 1) / 7);
    },
    isoYearWeek: function (date) {
      var d = new Date(date.getTime());
      d.setUTCDate(d.getUTCDate() + 4 - (d.getUTCDay() || 7));
      var yearStart = new Date(Date.UTC(d.getUTCFullYear(), 0, 1));
      var week = Math.ceil((((d - yearStart) / 86400000) + 1) / 7);
      return t("{year}-W{week}", { year: d.getUTCFullYear(), week: String(week).padStart(2, "0") });
    },
    onDrilldownKeydown: function (event, filter) {
      if (event.key === "Enter" || event.key === " ") {
        event.preventDefault();
        this.openTableView(filter);
      }
    },
    currentMonday: function () {
      var monday = this.parseDate(new Date().toISOString().slice(0, 10));
      monday.setUTCDate(monday.getUTCDate() - ((monday.getUTCDay() + 6) % 7));
      return monday;
    },
    openDatePicker: function () {
      var input = this.$refs.periodDatePicker;
      if (!input) return;
      if (typeof input.showPicker === "function") {
        try {
          input.showPicker();
          return;
        } catch (e) {
          // fallback to focus and click
        }
      }
      input.focus();
      input.click();
    },
    onDatePicked: function (event) {
      var val = event && event.target && event.target.value ? event.target.value.trim() : null;
      if (val) {
        this.selectDate(val);
      }
    },
    selectDate: function (dateStr) {
      if (!dateStr) return;
      var date = this.parseDate(dateStr);
      date.setUTCDate(date.getUTCDate() - ((date.getUTCDay() + 6) % 7));
      var weekStart = this.dateOnly(date);
      this.displayedWeekStart = weekStart;
      this.fetchCapacity(weekStart);
    },
    movePeriod: function (days) {
      var start = this.displayedWeekStart
        ? this.parseDate(this.displayedWeekStart)
        : this.currentMonday();
      start.setUTCDate(start.getUTCDate() + days);
      var weekStart = this.dateOnly(start);
      this.displayedWeekStart = weekStart;
      this.fetchCapacity(weekStart);
    },
    resetPeriod: function () {
      var weekStart = this.dateOnly(this.currentMonday());
      this.displayedWeekStart = weekStart;
      this.fetchCapacity(weekStart);
    },
    peopleCount: function (count) {
      return n("%n person", "%n people", Number(count || 0));
    },
    teamCount: function (count) {
      return n("%n team", "%n teams", count);
    },
    capacityClass: function (week) {
      if (week.overCapacity) return "portfolio-week__capacity--over";
      if (week.freeSlots === 0) return "portfolio-week__capacity--full";
      return "portfolio-week__capacity--ok";
    },
    // Free slots only exist for one team or one person; across all teams
    // the week reads as fine unless someone is overloaded.
    capacityStatus: function (week) {
      if (week.overCapacity) return n("%n person overloaded", "%n people overloaded", week.overloadedPeople);
      if (week.freeSlots === 0) return t("No room left");
      if (week.freeSlots !== null && week.freeSlots !== undefined) return n("%n free slot", "%n free slots", week.freeSlots);
      if (week.totalActive === 0) return t("No active projects");
      return t("Within capacity");
    },
    capacityDetail: function (week) {
      return week.fullPeople ? t("{people} full", { people: this.peopleCount(week.fullPeople) }) : "";
    },
    refreshPortfolio: function () {
      this.fetchPortfolio();
      this.fetchCapacity(this.displayedWeekStart || this.dateOnly(this.currentMonday()));
    },
    fetchCapacity: async function (weekStart) {
      if (!this.organizationId) return;
      var requestId = ++this.capacityRequestId;
      this.capacityLoading = true;
      this.capacityError = null;
      this.selectedGap = null;
      try {
        var start = weekStart || this.displayedWeekStart || this.dateOnly(this.currentMonday());
        var params = { ...this.scopeParams(), weekStart: start };
        var response = await axios.get(
          generateUrl("/apps/projectcreatoraio/api/v1/portfolio/capacity"),
          { params: params },
        );
        if (requestId !== this.capacityRequestId) return;
        this.capacity = response.data;
        // Only "mine" lists the user's own teams; a team view lists none.
        if (this.scope === "mine") this.teams = response.data.teams || [];
        this.selectedGap = null;
        this.displayedWeekStart = response.data.period.weekStart;
      } catch (e) {
        if (requestId !== this.capacityRequestId) return;
        this.capacityError = t("Team capacity could not be loaded.");
      } finally {
        if (requestId === this.capacityRequestId) this.capacityLoading = false;
      }
    },
  },
};
</script>

<style scoped>
.portfolio { margin-bottom: var(--iz-gap); }
.portfolio__heading { margin: 0; padding: 0; }
button.portfolio__toggle { width: 100%; min-height: 0; margin: 0; padding: var(--iz-pad-card); border: 0; border-radius: 0; background: transparent; color: var(--iz-text); display: flex; align-items: center; gap: var(--iz-gap-tight); text-align: left; cursor: pointer; }
button.portfolio__toggle:hover { background: var(--iz-surface-subtle); }
button.portfolio__toggle:focus-visible { outline: none; box-shadow: inset 0 0 0 2px var(--iz-accent); }
.portfolio__toggle-title { display: flex; align-items: center; gap: var(--iz-gap-tight); }
.portfolio__toggle-title svg { width: 20px; height: 20px; color: var(--iz-accent); }
.portfolio__toggle-meta { margin-left: auto; color: var(--iz-text-secondary); font-size: var(--iz-fs-sm); font-weight: 600; }
.portfolio__chevron { width: 18px; height: 18px; color: var(--iz-text-muted); transition: transform var(--iz-transition), color var(--iz-transition); }
.portfolio__toggle:hover .portfolio__chevron, .portfolio__chevron--open { color: var(--iz-accent); }
.portfolio__chevron--open { transform: rotate(180deg); }
.portfolio__body { display: grid; gap: var(--iz-gap); padding: var(--iz-pad-panel); border-top: 1px solid var(--iz-border); background: var(--iz-surface-subtle); }
.portfolio__mode-nav { display: flex; justify-content: flex-end; margin-bottom: var(--iz-gap-tight); }
.portfolio-kpi--clickable, .portfolio__legend-row--clickable, .portfolio__gap-row--clickable { cursor: pointer; transition: transform var(--iz-transition), box-shadow var(--iz-transition); }
.portfolio-kpi--clickable:hover, .portfolio__gap-row--clickable:hover { transform: translateY(-1px); box-shadow: var(--iz-shadow, 0 2px 8px rgba(0, 0, 0, 0.08)); }
.portfolio-kpi--clickable:focus-visible, .portfolio__legend-row--clickable:focus-visible, .portfolio__gap-row--clickable:focus-visible { outline: 2px solid var(--iz-accent); outline-offset: 2px; }
.portfolio__period-note { font-size: var(--iz-fs-xs); color: var(--iz-text-muted); white-space: nowrap; }
.portfolio__link-btn { background: transparent; border: 0; padding: 0; cursor: pointer; font: inherit; text-align: left; }
.portfolio__link-btn:hover { text-decoration: underline; }
.portfolio__summary-view { display: grid; gap: var(--iz-gap); }
.portfolio__toolbar { display: flex; align-items: center; flex-wrap: wrap; gap: var(--iz-gap-tight); }
.portfolio__filter-group { display: flex; align-items: center; gap: var(--iz-gap-tight); min-width: 0; }
.portfolio__segmented { display: flex; overflow: hidden; border: 1px solid var(--iz-border); border-radius: var(--iz-radius); background: var(--iz-surface); }
.portfolio__segment { min-height: 0; padding: 7px 12px; border: 0; border-right: 1px solid var(--iz-border); border-radius: 0; background: transparent; color: var(--iz-text-secondary); font-size: var(--iz-fs-sm); font-weight: 600; white-space: nowrap; cursor: pointer; }
.portfolio__segment:last-child { border-right: 0; }
.portfolio__segment--active { background: var(--iz-accent); color: var(--iz-accent-text); }
.portfolio__segment--icon { display: flex; align-items: center; justify-content: center; padding: 7px 9px; }
.portfolio__segment--icon svg { width: 14px; height: 14px; }
.portfolio__period-stepper { display: flex; align-items: center; overflow: hidden; border: 1px solid var(--iz-border); border-radius: var(--iz-radius); background: var(--iz-surface); }
.portfolio__period-display { display: flex; align-items: center; gap: 6px; padding: 7px 10px; border: 0; border-right: 1px solid var(--iz-border); background: transparent; color: var(--iz-text); font-size: var(--iz-fs-sm); font-weight: 600; white-space: nowrap; font-family: inherit; }
.portfolio__period-display svg { width: 15px; height: 15px; color: var(--iz-accent); }
.portfolio__period-display--clickable { cursor: pointer; transition: background 0.15s ease, color 0.15s ease; position: relative; }
.portfolio__period-display--clickable:hover { background: var(--iz-surface-hover, rgba(0, 0, 0, 0.04)); color: var(--iz-accent); }
.portfolio__period-display--clickable:focus-visible { outline: 2px solid var(--iz-accent); outline-offset: -2px; }
.portfolio__date-input-hidden { position: absolute; width: 0; height: 0; opacity: 0; pointer-events: none; border: 0; padding: 0; margin: 0; }
.portfolio__capacity { display: flex; align-items: center; gap: var(--iz-gap-tight); margin-left: auto; padding-left: var(--iz-gap); border-left: 1px solid var(--iz-border); color: var(--iz-text); }
.portfolio__capacity > svg { width: 22px; height: 22px; flex: 0 0 22px; color: var(--iz-accent); }
.portfolio__capacity-controls { display: flex; align-items: center; gap: var(--iz-gap-tight); }
.portfolio__capacity-controls .iz-select { width: auto; min-width: 130px; }
.portfolio__capacity-meta { color: var(--iz-text-secondary); font-size: var(--iz-fs-xs); white-space: nowrap; }
.portfolio__capacity span { display: grid; gap: 2px; }
.portfolio__capacity small, .portfolio-kpi small, .portfolio__gap-copy small, .portfolio-week small { color: var(--iz-text-secondary); font-size: var(--iz-fs-xs); }
.portfolio__kpis { gap: var(--iz-gap); }
.portfolio-kpi { flex-direction: row; align-items: center; gap: var(--iz-gap); padding: var(--iz-pad-card); }
.portfolio-kpi__icon { width: 48px; height: 48px; flex: 0 0 48px; display: grid; place-items: center; border-radius: var(--iz-radius-pill); background: color-mix(in srgb, currentColor 14%, transparent); }
.portfolio-kpi__icon svg { width: 26px; height: 26px; }
.portfolio-kpi__ring { width: 24px; height: 24px; border: 4px solid currentColor; border-right-color: transparent; border-radius: var(--iz-radius-pill); }
.portfolio-kpi__copy { display: grid; min-width: 0; }
.portfolio-kpi__value { color: var(--iz-text); font-size: var(--iz-fs-2xl); line-height: 1; }
.portfolio-kpi__label { color: var(--iz-text); font-size: var(--iz-fs-md); font-weight: 700; }
.portfolio-kpi__status-breakdown { display: flex; flex-wrap: wrap; align-items: center; gap: 4px 8px; margin-top: 8px; padding-top: 6px; border-top: 1px solid var(--iz-border); }
.portfolio-kpi__status-item { display: inline-flex; align-items: center; gap: 4px; font-size: var(--iz-fs-xs); color: var(--iz-text-secondary); white-space: nowrap; }
.portfolio-kpi__status-count { color: var(--iz-text); font-weight: 700; font-variant-numeric: tabular-nums; }
.portfolio-kpi__status-label { font-size: var(--iz-fs-xs); }
.portfolio-kpi__status-dot { width: 7px; height: 7px; border-radius: var(--iz-radius-pill); flex: 0 0 7px; }
.portfolio-kpi__status-dot--active { background-color: var(--iz-success, #1f7a3e); }
.portfolio-kpi__status-dot--waiting { background-color: var(--iz-cat-4, #d98a2b); }
.portfolio-kpi__status-dot--on-hold { background-color: var(--iz-text-muted, #9a94a2); }
.portfolio-kpi__status-dot--done { background-color: var(--iz-cat-5, #7c5cbf); }
.portfolio-kpi__status-dot--archived { background-color: var(--iz-text-secondary, #64748b); }
.portfolio__row-arrow { width: 16px; height: 16px; flex: 0 0 auto; color: var(--iz-accent); }
.portfolio-kpi > .portfolio__row-arrow { margin-left: auto; }
.portfolio__overview-grid { display: grid; grid-template-columns: minmax(0, 3fr) minmax(360px, 2fr); gap: var(--iz-gap); }
.portfolio__status-content { display: grid; grid-template-columns: 220px minmax(0, 1fr); align-items: center; gap: var(--iz-gap); }
.portfolio__donut { width: 180px; aspect-ratio: 1; margin: auto; display: grid; place-items: center; border-radius: var(--iz-radius-pill); }
.portfolio__donut::before { content: ""; grid-area: 1 / 1; width: 55%; aspect-ratio: 1; border-radius: var(--iz-radius-pill); background: var(--iz-surface); }
.portfolio__donut span { grid-area: 1 / 1; z-index: 1; display: grid; text-align: center; }
.portfolio__donut strong { font-size: var(--iz-fs-2xl); color: var(--iz-text); }
.portfolio__donut small { color: var(--iz-text-secondary); font-size: var(--iz-fs-xs); }
.portfolio__legend { border: 1px solid var(--iz-border); border-radius: var(--iz-radius); overflow: hidden; background: var(--iz-surface); }
.portfolio__legend-header { display: grid; grid-template-columns: auto minmax(75px, auto) minmax(0, 1fr) minmax(54px, auto) minmax(46px, auto) 16px; align-items: center; gap: var(--iz-gap-tight); padding: 8px 12px; background: var(--iz-surface-subtle); border-bottom: 1px solid var(--iz-border); color: var(--iz-text-secondary); font-size: var(--iz-fs-xs); font-weight: 700; text-transform: uppercase; letter-spacing: 0.04em; user-select: none; }
.portfolio__legend-th-progression { grid-column: 1 / 4; }
.portfolio__legend-th-count, .portfolio__legend-th-share { text-align: right; }
.portfolio__legend-row { display: grid; grid-template-columns: auto minmax(75px, auto) minmax(0, 1fr) minmax(54px, auto) minmax(46px, auto) 16px; align-items: center; gap: var(--iz-gap-tight); min-height: 42px; padding: 0 12px; border-bottom: 1px solid var(--iz-border); color: var(--iz-text-secondary); font-size: var(--iz-fs-sm); }
.portfolio__legend-row:last-child { border-bottom: 0; }
.portfolio__legend-row > strong:first-of-type { color: var(--iz-text); }
.portfolio__legend-count { text-align: right; color: var(--iz-text); font-variant-numeric: tabular-nums; }
.portfolio__legend-percent { text-align: right; font-variant-numeric: tabular-nums; }
.portfolio__status-state { grid-column: 1 / -1; display: flex; align-items: center; justify-content: center; gap: var(--iz-gap-tight); min-height: 180px; }
.portfolio__untracked { margin: var(--iz-gap-tight) 0 0; color: var(--iz-text-secondary); font-size: var(--iz-fs-xs); }
.portfolio__legend-dot { width: 10px; height: 10px; flex: 0 0 10px; border-radius: var(--iz-radius-pill); background: currentColor; }
.tone-accent { color: var(--iz-accent); }.tone-warning { color: var(--iz-warning); }.tone-success { color: var(--iz-success); }.tone-danger { color: var(--iz-danger); }.tone-neutral { color: var(--iz-text-muted); }.tone-cat-1 { color: var(--iz-cat-1); }.tone-cat-4 { color: var(--iz-cat-4); }
.portfolio__danger-title { display: flex; align-items: center; gap: var(--iz-gap-tight); }
.portfolio__danger-title svg { width: 22px; height: 22px; color: var(--iz-danger); }
.portfolio__link { color: var(--iz-accent); font-size: var(--iz-fs-sm); font-weight: 600; }
.portfolio__gap-list { display: grid; gap: var(--iz-gap-tight); }
.portfolio__gap-row { display: grid; grid-template-columns: auto minmax(0, 1fr) auto auto auto; gap: var(--iz-gap-tight); padding: var(--iz-pad-row); }
.portfolio__pin { width: 18px; height: 18px; color: var(--iz-accent); }
.portfolio__gap-copy { display: grid; min-width: 0; }
.portfolio__workload-header { align-items: center; }
.portfolio__capacity-note { padding: 8px 12px; border-radius: var(--iz-radius); background: var(--iz-accent-bg); color: var(--iz-accent-bg-text); font-size: var(--iz-fs-sm); }
.portfolio__team-select { display: grid; gap: 2px; min-width: 150px; }
.portfolio__team-select .iz-select { width: auto; min-width: 150px; }
.portfolio__team-error { color: var(--iz-danger-text); }
.portfolio__weeks { display: grid; grid-template-columns: repeat(6, minmax(150px, 1fr)); gap: var(--iz-gap-tight); overflow-x: auto; }
.portfolio-week { display: grid; gap: var(--iz-gap-tight); min-width: 150px; }
.portfolio-week header { display: flex; justify-content: space-between; gap: var(--iz-gap-tight); align-items: baseline; }
.portfolio-week header > strong { color: var(--iz-text); font-size: var(--iz-fs-lg); }
.portfolio-week__row, .portfolio-week__total { display: grid; grid-template-columns: auto minmax(0, 1fr) auto; align-items: center; gap: 7px; color: var(--iz-text-secondary); font-size: var(--iz-fs-xs); }
.portfolio-week__total { padding-top: var(--iz-gap-tight); border-top: 1px solid var(--iz-border); color: var(--iz-text); }
.portfolio-week__capacity { display: flex; justify-content: space-between; gap: 5px; margin-top: auto; padding: 8px 10px; border-radius: var(--iz-radius); font-size: var(--iz-fs-xs); }
.portfolio-week__capacity--ok { background: var(--iz-success-bg); color: var(--iz-success-text); }
.portfolio-week__capacity--full { background: var(--iz-warning-bg); color: var(--iz-warning-text); }
.portfolio-week__capacity--over { background: var(--iz-danger-bg); color: var(--iz-danger-text); }
@media (max-width: 1200px) { .portfolio__overview-grid { grid-template-columns: 1fr; } }
@media (max-width: 920px) { .portfolio__capacity { width: 100%; margin-left: 0; padding: var(--iz-gap-tight) 0 0; border-left: 0; border-top: 1px solid var(--iz-border); } }
@media (max-width: 720px) { .portfolio__body { padding: var(--iz-pad-card); }.portfolio__filter-group { width: 100%; align-items: flex-start; flex-direction: column; }.portfolio__period-stepper { width: 100%; justify-content: space-between; }.portfolio__period-display { flex: 1 1 auto; justify-content: center; font-size: var(--iz-fs-xs); }.portfolio__segmented { width: 100%; overflow-x: auto; }.portfolio__segment { flex: 1 0 auto; text-align: center; }.portfolio__status-content { grid-template-columns: 1fr; }.portfolio__overview-grid { grid-template-columns: minmax(0, 1fr); }.portfolio__gap-row { grid-template-columns: auto minmax(0, 1fr) auto; }.portfolio__gap-row > strong { grid-column: 2; }.portfolio__gap-row .iz-badge { grid-column: 2; justify-self: start; }.portfolio__gap-row .portfolio__row-arrow { grid-column: 3; grid-row: 1 / 4; }.portfolio__toggle-meta { display: none; }.portfolio__workload-header { align-items: flex-start; flex-direction: column; } }
@media (prefers-reduced-motion: reduce) { .portfolio__chevron { transition: none; } }
</style>
