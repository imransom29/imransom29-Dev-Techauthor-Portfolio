<img width="1238" height="628" alt="Screenshot 2026-12-12 at 5 11 30 PM" src="https://github.com/user-attachments/assets/e6b8c3ed-6c6f-4d0b-a9af-ddbdcea2718f" />

Task: Add Cover Reveal and 3D Parallel page transitions to WIMT Evaluation Studio
Context

WIMT Evaluation Studio is our LLM evaluation platform. The frontend is React + TypeScript + Tailwind with a left sidebar of tabs (Home, Evaluation, Model Playground, Prompt Hub, Golden Dataset, Data & Traces, Runs & Results, Comparisons, Reports, Settings). The theme is brown and gold on a cream background. The FastAPI backend is not part of this task.

I want two motion effects, each with a clear job:

Cover Reveal is used when the user switches tabs. Five brown-gold panels rise and cover the content area, the tab name appears in the middle, the route changes underneath (the new tab can finish loading while hidden), then the panels leave upward and the page content rises in.
3D Parallel is used when the user clicks something inside the current tab, for example opening a run from Runs & Results, moving to the next item, or going back to the tab's list. The old page slides out, the new page slides in from the other side, and at the same time a persistent 3D point cloud behind the content morphs into a new shape.
The 3D shape must come from the current tab and its data. It is not decoration. A run detail page shows that run's score distribution as 3D bars in fail/review/pass colours, a KPI page shows that KPI's trend as a 3D ribbon, a comparison shows one column per model, and so on (see the mapping table below).
Browser back/forward cannot be animated with a snapshot, because the old page is already gone. In that case the new page slides in from the left and the 3D shape still updates.

The code for all of this is written and included at the end of this prompt (three files). It was tested in React 18 StrictMode with React Router 6 and a small test app: tab switch with cover, cover held until data loaded, in-tab drill-down forward and back with parallel, sidebar outside the stage, and the fallback shape. It has not been run inside the Studio repo yet. Your job is to integrate it into the real app.

How the code works (read before integrating)
StudioTransitions (provider) wraps the whole layout, sidebar included, so sidebar links can trigger transitions. It owns the rule: if the tab of the target path differs from the current one, it runs a cover; otherwise it runs a parallel. By default the tab is the first path segment (/runs/42 → runs). Pass a tabOf prop if Studio routes share a prefix (for example /studio/runs/42).
TransitionStage is the routed content area. It renders four layers: the point cloud canvas (behind), a ghost layer for the old-page snapshot, the page itself (scrolls), and the cover (on top).
The parallel effect uses a DOM snapshot of the old page, including canvas pixels, rather than a second React tree. Because of this it works with any React Router v6 setup, and old pages never re-render with new params.
useStudioNavigate() returns go(to, opts), and StudioLink is a real <a href> that calls it. Middle-click and cmd/ctrl-click still open a new browser tab.
useSceneShape(factory, deps, { anchor }) is called by a page to choose its 3D shape. anchor is a ref to an empty "scene slot" div in the page header. The cloud centres on it and follows it while the page scrolls. Without an anchor, the cloud sits in the top-right of the content area. Pages that never call it automatically get the Studio "Angle" logo shape.
useCoverReady(isReady) keeps the cover up until a tab's data has loaded (maximum 3 s), so users never see a loading flash behind the cover.
Elements marked data-rise fade and rise in with a stagger after each transition (the first 10 found).
Built-in safeguards:
prefers-reduced-motion turns off all motion. Navigation becomes plain and shapes switch instantly.
The cloud pauses when the browser tab is hidden.
enabled={false} is a kill switch.
speed={3} gives slow motion while you tune the effects.
Integration steps
Check the stack first. Confirm React 18+ and React Router v6 or v7, since the code uses useNavigate, useLocation, useNavigationType and useHref. If the app uses a different router, stop and report in the PR description instead of rewriting the code.
Add the files under src/transitions/, or wherever the repo keeps shared UI utilities. Keep the code as written. Only change import paths, lint fixes required by repo rules, and the palette mapping (step 9).
Wire the layout. Wrap the app layout in <StudioTransitions tabLabels={...}> and replace the current content wrapper (the element that holds <Outlet />) with <TransitionStage className="...">. Move the content area's background colour onto TransitionStage. Build tabLabels from the existing sidebar config so there is one source of truth for tab names. If any route-level transition already exists (for example framer-motion AnimatePresence around the outlet), remove only that route-level wrapper and mention it in the PR.
Wire the sidebar. Keep the existing NavLink styling and active state. Intercept plain left clicks and call go(item.path, { label: item.label }) instead of the default navigation:
tsx
const go = useStudioNavigate();
<NavLink
  to={item.path}
  onClick={(e) => {
    if (e.button !== 0 || e.metaKey || e.ctrlKey || e.shiftKey || e.altKey) return;
    e.preventDefault();
    void go(item.path, { label: item.label });
  }}
/>
Wire in-tab navigation. Inside each tab, every element that opens another page in the same tab (table rows, cards, "Open" buttons, next/previous links) should use StudioLink or go(). "Back" buttons on detail pages must call go(parentPath, { direction: 'back' }) instead of navigate(-1), so the slide goes the right way and stays inside the app.
Make page backgrounds transparent. Page root wrappers must not paint an opaque background, otherwise they hide the cloud. Cards and panels stay opaque as they are now.
Add a scene slot to each page header that uses a shape: an empty aria-hidden div on the right of the title, about h-40 w-64 on desktop and smaller on narrow screens. Pass it as anchor.
Call useSceneShape in each page, following the mapping table below. Build shapes only from data the page already has. Do not add new API calls for this.
Map the palette. Map PALETTE in pointCloud.tsx to the Studio's Tailwind colour tokens if they differ (gold, ink/brown-grey, pass, review, fail).
Hold the cover while loading. In each tab's landing page, call useCoverReady(!isLoading) with the page's existing loading flag (react-query isLoading or equivalent).
Mark rise elements. Add data-rise to each page's header and its main cards or sections (about 10 or fewer per page).
Add a config flag. Add VITE_STUDIO_TRANSITIONS (or the repo's equivalent config mechanism), default on, and pass it to enabled as a kill switch.
Shape mapping per tab

Use the real routes and data fields you find in the repo. If a field in this table does not exist, use the fallback in the last column. Score thresholds: use the Studio's verdict thresholds from config if they exist; otherwise use { review: 0.5, pass: 0.8 }.

Tab	Tab landing page	Pages opened inside the tab → shape	Fallback if the data is missing
Home	sphere()	KPI detail → ribbon(kpi.weeklyValues)	sphere()
Evaluation	sphere()	Evaluation result → histogram(binScores(rowScores))	angle()
Model Playground	sphere()	Session or model page → helix(turnCount)	helix(3)
Prompt Hub	helix(8)	Prompt detail → helix(prompt.versions.length)	helix(3)
Golden Dataset	sheets(datasetCount)	Dataset detail → sheets(dataset.rowCount)	sheets(100)
Data & Traces	cube()	Trace detail → waterfall(spans); dataset or file → sheets(rowCount)	cube()
Runs & Results	cube()	Run detail → histogram(binScores(rowScores))	cube()
Comparisons	columns(latestComparisonScores)	Comparison detail → columns(perModelMeanScore) (2–5 models)	cube()
Reports	ribbon(recentPassRates)	Report detail → histogram(binScores(rowScores))	ribbon([0, 1])
Settings	no call (automatic Angle logo)	no call	n/a

Notes for the table:

Trace spans for waterfall(spans): map each span to { start, duration, depth }. start and duration come from the span's start/end times (any unit, as long as it is consistent). depth is the number of parent hops to the root span (root = 0).
Score bins: binScores(scores, 10) turns per-row scores in [0, 1] into 10 bucket counts.
Cross-tab links go through the cover. If a Home card links to a page under another tab (for example a run under /runs/...), that is a tab switch, so it uses the cover. Keep that behaviour; it follows the rule.
Constraints
No new npm dependencies. The code needs only React and React Router.
No changes to API calls, data fetching, business logic or the backend.
Keep the provided algorithms and timings as they are. If something has to change to fit the repo, explain why in the PR.
Keep it accessible. Links stay real links, keyboard navigation works, focus is not trapped, and reduced motion is respected (this is already in the code; do not remove it).
Use the repo's strict TypeScript and lint settings. Fix lint issues without changing behaviour.
Keep the PR focused: only the transitions and the page wiring they need.
GPU chart flight (gpuFlight.ts) is out of scope for this PR. Do not integrate it.
Acceptance criteria
[ ] Clicking a different sidebar tab shows the brown-gold cover with that tab's name, then reveals the new tab. The previous tab's content is never visible after the cover lifts.
[ ] On a tab with slow data, the cover stays until the data is ready, up to 3 s.
[ ] Clicking an item inside a tab slides the old page out and the new page in, and the cloud morphs to that page's shape, built from that page's data.
[ ] Back buttons inside a tab slide in the reverse direction and return to the tab's list.
[ ] Browser back/forward works (slide in from the left) and the shape updates.
[ ] Pages without a shape show the Angle logo.
[ ] With prefers-reduced-motion: reduce, navigation is instant, shapes swap without animation and nothing moves continuously.
[ ] With the config flag off, navigation is plain and no cloud is rendered.
[ ] Middle-click and cmd/ctrl-click on any converted link open a new browser tab.
[ ] No console errors in dev (StrictMode) or in a production build. The type check and lint pass.
[ ] Scrolling a page keeps the cloud attached to its scene slot.
Test plan
Manual: run every row of the mapping table at desktop width and at about 400 px width, in light and dark themes if the app has both.
Automated: if the repo has Playwright or Cypress, add one smoke test that switches tabs (checks [data-studio-cover] becomes visible, then hidden) and one that opens a detail page (checks the new page's heading and that the ghost layer is empty after about 1.5 s). If there is no e2e setup, add a unit test for tabOf.
PR description must include
Short screen recordings or GIFs of one tab switch and one in-tab drill-down plus back.
The list of pages wired with useSceneShape and the data field used for each.
Anything you could not wire, and why.
Any existing route transition you removed.
Code

The three files below are complete. Put them in src/transitions/.

src/transitions/index.ts
ts
export { StudioTransitions, TransitionStage, StudioLink, useStudioNavigate, useCoverReady, tabOf } from './StudioTransitions';
export type { GoOptions, StudioLinkProps, StudioTransitionsProps } from './StudioTransitions';
export { useSceneShape, PointCloudCanvas, cloud, PALETTE, binScores, sphere, cube, ribbon, histogram, columns, sheets, waterfall, helix, angle } from './pointCloud';
export type { Shape, ShapeFactory, Palette, RGB, Span, MorphOptions } from './pointCloud';
src/transitions/StudioTransitions.tsx
tsx
/**
 * StudioTransitions.tsx — page transitions for WIMT Evaluation Studio.
 *
 * The rule:
 *   • Switching tabs (first path segment changes, e.g. /runs → /golden-dataset)  → COVER REVEAL
 *   • Clicking something inside the same tab (e.g. /runs → /runs/42)              → 3D PARALLEL
 *
 * Cover reveal: five brown-gold panels rise and cover the content area with the tab name,
 * the route changes underneath (data can load while hidden), then the panels leave upward.
 *
 * 3D parallel: the old page is snapshotted into a ghost layer, the route changes, then on
 * one timeline the ghost slides out, the new page slides in, and the persistent point cloud
 * morphs into the new page's shape (set by that page with useSceneShape).
 *
 * Works with any React Router v6 setup (no double rendering of routes), because the old
 * page is a DOM snapshot rather than a second React tree.
 */
import {
  createContext,
  useCallback,
  useContext,
  useEffect,
  useLayoutEffect,
  useMemo,
  useRef,
  type AnchorHTMLAttributes,
  type CSSProperties,
  type MouseEvent,
  type ReactNode,
  type RefObject,
} from 'react';
import { useHref, useLocation, useNavigate, useNavigationType } from 'react-router-dom';
import { angle, cloud, PointCloudCanvas } from './pointCloud';

/* ------------------------------------------------------------------ helpers */

const EASE_IO = 'cubic-bezier(.77,0,.18,1)';
const EASE_OUT = 'cubic-bezier(.16,1,.3,1)';
const COVER_COLORS = ['#3a2312', '#53331b', '#c8963e', '#53331b', '#3a2312'];

const reducedMotion = () => window.matchMedia('(prefers-reduced-motion: reduce)').matches;
const frames = (n = 1) => new Promise<void>((res) => { const step = (k: number) => (k <= 0 ? res() : requestAnimationFrame(() => step(k - 1))); step(n); });
const sleep = (ms: number) => new Promise<void>((res) => setTimeout(res, ms));
const segments = (path: string) => path.split(/[?#]/)[0].split('/').filter(Boolean);

/** The tab is the first path segment: /runs/42 → "runs", / → "". */
export const tabOf = (path: string) => segments(path)[0] ?? '';
const depthOf = (path: string) => segments(path).length;

const finished = (a: Animation) => a.finished.catch(() => undefined);

/** Fade-and-rise for elements marked data-rise (max 10, staggered). */
function riseIn(root: HTMLElement | null, delay: number, scale: number): Promise<unknown> {
  if (!root) return Promise.resolve();
  const els = Array.from(root.querySelectorAll<HTMLElement>('[data-rise]')).slice(0, 10);
  return Promise.all(els.map((el, i) => finished(el.animate(
    [{ opacity: 0, transform: 'translateY(24px)' }, { opacity: 1, transform: 'none' }],
    { duration: 650 * scale, delay: (delay + i * 60) * scale, easing: EASE_OUT, fill: 'backwards' },
  ))));
}

/** A static copy of the current page (canvas pixels included) to slide out. */
function snapshot(page: HTMLElement): HTMLElement {
  const ghost = document.createElement('div');
  Object.assign(ghost.style, { position: 'absolute', inset: '0', overflow: 'hidden', pointerEvents: 'none' });
  const copy = page.cloneNode(true) as HTMLElement;
  Object.assign(copy.style, { position: 'absolute', left: '0', right: '0', top: `${-page.scrollTop}px`, bottom: 'auto', height: 'auto', overflow: 'visible', opacity: '1', transform: 'none' });
  const src = page.querySelectorAll('canvas'), dst = copy.querySelectorAll('canvas');
  src.forEach((c, i) => {
    const d = dst[i];
    if (!d) return;
    d.width = c.width;
    d.height = c.height;
    try { d.getContext('2d')?.drawImage(c, 0, 0); } catch { /* WebGL or tainted canvas: stays blank in the ghost */ }
  });
  copy.querySelectorAll('[id]').forEach((el) => el.removeAttribute('id'));
  copy.removeAttribute('id');
  copy.removeAttribute('data-studio-page');
  copy.setAttribute('aria-hidden', 'true');
  copy.setAttribute('inert', '');
  ghost.appendChild(copy);
  return ghost;
}

/* ------------------------------------------------------------------ context */

export interface GoOptions {
  /** Text on the cover. Default: tabLabels[tab] or the tab name. */
  label?: string;
  /** Parallel slide direction. Default: deeper path = forward, shallower = back. */
  direction?: 'forward' | 'back';
  /** Force a style. Default 'auto' applies the tab rule. */
  kind?: 'auto' | 'cover' | 'parallel' | 'none';
}

interface StageRefs {
  page: RefObject<HTMLDivElement>;
  ghost: RefObject<HTMLDivElement>;
  cover: RefObject<HTMLDivElement>;
  label: RefObject<HTMLParagraphElement>;
}

interface Ctx {
  go: (to: string, opts?: GoOptions) => Promise<void>;
  holdCover: () => () => void;
  refs: StageRefs;
  points: number;
  enabled: boolean;
}

const TransitionsContext = createContext<Ctx | null>(null);

function useTransitionsContext(): Ctx {
  const ctx = useContext(TransitionsContext);
  if (!ctx) throw new Error('Wrap the layout (sidebar + content) in <StudioTransitions>.');
  return ctx;
}

/* ------------------------------------------------------------------ provider */

export interface StudioTransitionsProps {
  children: ReactNode;
  /** Cover text per tab segment, e.g. { runs: 'Runs & Results', 'golden-dataset': 'Golden Dataset' }. */
  tabLabels?: Record<string, string>;
  /** Number of points in the 3D cloud. Default 540. */
  points?: number;
  /** Multiply every duration (3 = slow motion while tuning). Default 1. */
  speed?: number;
  /** Kill switch: false = plain navigation and no point cloud. Default true. */
  enabled?: boolean;
  /** Which tab a path belongs to. Default: first path segment. Override if routes share a prefix (e.g. /studio/runs). */
  tabOf?: (path: string) => string;
}

/**
 * Wrap the whole layout (sidebar AND content) so sidebar links can use the transitions too,
 * and put <TransitionStage> where the routed content goes:
 *
 *   <StudioTransitions tabLabels={TAB_LABELS}>
 *     <div className="flex h-screen">
 *       <Sidebar />                                   // uses <StudioLink> for tabs
 *       <TransitionStage className="flex-1 bg-studio-cream">
 *         <Outlet />
 *       </TransitionStage>
 *     </div>
 *   </StudioTransitions>
 */
export function StudioTransitions({ children, tabLabels = {}, points = 540, speed = 1, enabled = true, tabOf: tabOfProp }: StudioTransitionsProps) {
  const navigate = useNavigate();
  const location = useLocation();
  const navType = useNavigationType();
  const pageRef = useRef<HTMLDivElement>(null);
  const ghostRef = useRef<HTMLDivElement>(null);
  const coverRef = useRef<HTMLDivElement>(null);
  const labelRef = useRef<HTMLParagraphElement>(null);
  const pathRef = useRef(location.pathname);
  const busy = useRef(false);
  const holds = useRef({ count: 0, waiters: [] as (() => void)[] });
  const firstRender = useRef(true);
  const labelsRef = useRef(tabLabels);
  labelsRef.current = tabLabels;
  const speedRef = useRef(speed);
  speedRef.current = speed;
  const enabledRef = useRef(enabled);
  enabledRef.current = enabled;
  const tabRef = useRef(tabOfProp ?? tabOf);
  tabRef.current = tabOfProp ?? tabOf;

  useLayoutEffect(() => { pathRef.current = location.pathname; }, [location.pathname]);

  /** Wait until the router has actually rendered `to` (lazy routes may take a moment). */
  const arrived = useCallback(async (to: string) => {
    const want = to.split(/[?#]/)[0];
    for (let i = 0; i < 60 && pathRef.current !== want; i++) await frames(1);
    await frames(1);
  }, []);

  const holdCover = useCallback(() => {
    holds.current.count++;
    let done = false;
    return () => {
      if (done) return;
      done = true;
      holds.current.count--;
      if (holds.current.count <= 0) holds.current.waiters.splice(0).forEach((f) => f());
    };
  }, []);

  const waitForHolds = useCallback((maxMs: number) => {
    if (holds.current.count <= 0) return Promise.resolve();
    return Promise.race([new Promise<void>((res) => holds.current.waiters.push(res)), sleep(maxMs)]);
  }, []);

  const runCover = useCallback(async (to: string, label: string) => {
    const cover = coverRef.current, text = labelRef.current, page = pageRef.current;
    if (!cover || !text) { navigate(to); return; }
    const x = speedRef.current, panels = Array.from(cover.querySelectorAll<HTMLElement>('[data-panel]'));
    cover.style.visibility = 'visible';
    text.textContent = label;
    await Promise.all(panels.map((p, i) => finished(p.animate(
      [{ transform: 'translateY(101%)' }, { transform: 'translateY(0)' }],
      { duration: 620 * x, delay: i * 55 * x, easing: EASE_IO, fill: 'forwards' },
    ))));
    text.animate([{ opacity: 0, transform: 'translateY(16px)' }, { opacity: 1, transform: 'none' }], { duration: 360 * x, easing: EASE_OUT, fill: 'forwards' });
    navigate(to);
    await arrived(to);
    if (page) page.scrollTop = 0;
    await waitForHolds(3000);             // pages using useCoverReady() keep the cover up while loading
    await sleep(250 * x);
    text.animate([{ opacity: 1 }, { opacity: 0 }], { duration: 220 * x, fill: 'forwards' });
    await Promise.all([
      ...panels.map((p, i) => finished(p.animate(
        [{ transform: 'translateY(0)' }, { transform: 'translateY(-101%)' }],
        { duration: 620 * x, delay: i * 55 * x, easing: EASE_IO, fill: 'forwards' },
      ))),
      riseIn(page, 240, x),
    ]);
    cover.style.visibility = 'hidden';
    [...panels, text].forEach((el) => el.getAnimations().forEach((a) => a.cancel()));
  }, [arrived, navigate, waitForHolds]);

  const runParallel = useCallback(async (to: string, dir: 'forward' | 'back') => {
    const page = pageRef.current, layer = ghostRef.current;
    if (!page || !layer) { navigate(to); return; }
    const x = speedRef.current, s = dir === 'forward' ? 1 : -1, ghost = snapshot(page);
    layer.appendChild(ghost);
    page.style.opacity = '0';            // hide the swap until the slide starts
    navigate(to);
    await arrived(to);
    page.scrollTop = 0;
    page.style.opacity = '';
    await Promise.all([
      finished(ghost.animate([{ transform: 'none', opacity: 1 }, { transform: `translateX(${-s * 30}%)`, opacity: 0 }], { duration: 900 * x, easing: EASE_IO, fill: 'forwards' })),
      finished(page.animate([{ transform: `translateX(${s * 30}%)`, opacity: 0 }, { transform: 'none', opacity: 1 }], { duration: 900 * x, delay: 200 * x, easing: EASE_OUT, fill: 'backwards' })),
      riseIn(page, 340, x),
    ]);
    ghost.remove();
  }, [arrived, navigate]);

  const go = useCallback(async (to: string, opts: GoOptions = {}) => {
    const from = pathRef.current;
    if (busy.current || to.split(/[?#]/)[0] === from) return;
    const kind = opts.kind && opts.kind !== 'auto' ? opts.kind : tabRef.current(to) !== tabRef.current(from) ? 'cover' : 'parallel';
    if (!enabledRef.current || kind === 'none' || reducedMotion()) { navigate(to); return; }
    busy.current = true;
    try {
      if (kind === 'cover') {
        const tab = tabRef.current(to);
        await runCover(to, opts.label ?? labelsRef.current[tab] ?? (tab ? tab.replace(/-/g, ' ').replace(/^\w/, (c) => c.toUpperCase()) : 'Home'));
      } else {
        await runParallel(to, opts.direction ?? (depthOf(to) >= depthOf(from) ? 'forward' : 'back'));
      }
    } catch (e) {
      console.warn('[StudioTransitions]', e);
      if (pathRef.current !== to.split(/[?#]/)[0]) navigate(to);
    } finally {
      if (pageRef.current) pageRef.current.style.opacity = '';
      if (coverRef.current) coverRef.current.style.visibility = 'hidden';
      ghostRef.current?.replaceChildren();
      busy.current = false;
    }
  }, [navigate, runCover, runParallel]);

  // Browser back / forward: the old page is already gone, so slide the new one in from the left.
  useEffect(() => {
    if (firstRender.current) { firstRender.current = false; return; }
    if (navType !== 'POP' || busy.current || !enabledRef.current || reducedMotion()) return;
    pageRef.current?.animate([{ transform: 'translateX(-24%)', opacity: 0 }, { transform: 'none', opacity: 1 }], { duration: 700 * speedRef.current, easing: EASE_OUT });
  }, [location.key, navType]);

  // Pages without useSceneShape fall back to the Angle logo.
  useEffect(() => {
    const k = location.key;
    let live = true;
    frames(3).then(() => { if (live && cloud.lastKey !== k) cloud.morphTo(angle(), { key: k }); });
    return () => { live = false; };
  }, [location.key]);

  const value = useMemo<Ctx>(
    () => ({ go, holdCover, points, enabled, refs: { page: pageRef, ghost: ghostRef, cover: coverRef, label: labelRef } }),
    [go, holdCover, points, enabled],
  );

  return <TransitionsContext.Provider value={value}>{children}</TransitionsContext.Provider>;
}

/** The routed content area: point cloud behind, page in the middle, cover on top. */
export function TransitionStage({ children, className, style }: { children: ReactNode; className?: string; style?: CSSProperties }) {
  const { refs, points, enabled } = useTransitionsContext();
  return (
    <div className={className} style={{ position: 'relative', overflow: 'hidden', isolation: 'isolate', ...style }}>
      {enabled && <PointCloudCanvas points={points} />}
      <div ref={refs.ghost} style={{ position: 'absolute', inset: 0, zIndex: 1, pointerEvents: 'none' }} />
      <div ref={refs.page} data-studio-page style={{ position: 'absolute', inset: 0, zIndex: 2, overflowY: 'auto', overscrollBehavior: 'contain' }}>
        {children}
      </div>
      <div ref={refs.cover} data-studio-cover aria-hidden="true" style={{ position: 'absolute', inset: 0, zIndex: 3, display: 'flex', pointerEvents: 'none', visibility: 'hidden' }}>
        {COVER_COLORS.map((c, i) => <div key={i} data-panel style={{ flex: 1, background: c, transform: 'translateY(101%)' }} />)}
        <p ref={refs.label} style={{ position: 'absolute', inset: 0, margin: 0, display: 'grid', placeItems: 'center', padding: 16, textAlign: 'center', color: '#f3e7d3', font: '800 clamp(28px,6vw,52px)/1.05 Manrope, Inter, system-ui, sans-serif', opacity: 0 }} />
      </div>
    </div>
  );
}

/* ------------------------------------------------------------------ hooks + link */

/** Returns go(to, opts): applies the tab rule (cover between tabs, parallel inside a tab). */
export function useStudioNavigate(): Ctx['go'] {
  return useTransitionsContext().go;
}

/**
 * Keep the cover up until this page's data is ready (max 3 s). Call in tab landing pages:
 *   const { isLoading } = useRuns();
 *   useCoverReady(!isLoading);
 */
export function useCoverReady(isReady: boolean): void {
  const { holdCover } = useTransitionsContext();
  const release = useRef<(() => void) | null>(null);
  useLayoutEffect(() => {
    release.current = holdCover();
    return () => release.current?.();
  }, [holdCover]);
  useEffect(() => { if (isReady) release.current?.(); }, [isReady]);
}

export interface StudioLinkProps extends Omit<AnchorHTMLAttributes<HTMLAnchorElement>, 'href'> {
  to: string;
  transition?: GoOptions;
}

/** A real <a href> (middle-click and cmd-click still open a new tab) that navigates with the tab rule. */
export function StudioLink({ to, transition, onClick, children, ...rest }: StudioLinkProps) {
  const go = useStudioNavigate();
  const href = useHref(to);
  const handle = (e: MouseEvent<HTMLAnchorElement>) => {
    onClick?.(e);
    if (e.defaultPrevented || e.button !== 0 || e.metaKey || e.ctrlKey || e.shiftKey || e.altKey) return;
    e.preventDefault();
    void go(to, transition);
  };
  return <a href={href} onClick={handle} {...rest}>{children}</a>;
}
src/transitions/pointCloud.tsx
tsx
/**
 * pointCloud.tsx — the persistent 3D point cloud behind the Studio content area.
 *
 * One cloud lives for the whole session (it is never unmounted on navigation). Each page
 * tells it which shape to become with useSceneShape(). The shape is built from that page's
 * own data, so the background always says something about where you are:
 *
 *   run detail     → histogram(run.scoreBins)        3D bars in fail / review / pass colours
 *   KPI detail     → ribbon(kpi.weeklySeries)        the KPI's trend as a 3D ribbon
 *   comparison     → columns(modelScores)            one column per model, winner in gold
 *   dataset detail → sheets(dataset.rowCount)        a stack of sheets
 *   trace detail   → waterfall(trace.spans)          span bars by start, duration and depth
 *   prompt detail  → helix(prompt.versionCount)      one turn per version
 *   overview pages → sphere() / cube()
 *   anything else  → angle()                         the Studio "Angle" logo (automatic fallback)
 *
 * Drawn with Canvas 2D (about 540 points), so there is no WebGL or extra dependency.
 */
import { useEffect, useRef, type CSSProperties, type DependencyList, type RefObject } from 'react';
import { useLocation } from 'react-router-dom';

/* ------------------------------------------------------------------ types + palette */

export type RGB = [number, number, number];

export interface Palette {
  gold: RGB;
  ink: RGB;
  pass: RGB;
  review: RGB;
  fail: RGB;
}

/** Map these to the Studio's Tailwind tokens if they differ. */
export const PALETTE: Palette = {
  gold: [200, 150, 62],
  ink: [118, 102, 90],
  pass: [47, 125, 79],
  review: [176, 116, 25],
  fail: [179, 64, 47],
};

export interface Shape {
  positions: Float32Array; // x,y,z per point, roughly inside [-1, 1]; +y is down
  colors: Float32Array;    // r,g,b per point, 0..255
  spin: boolean;           // true: keeps turning; false: faces the viewer (data shapes)
}

export type ShapeFactory = (n: number, p: Palette) => Shape;

type Put = (x: number, y: number, z: number, c: RGB) => void;

function make(n: number, spin: boolean, fill: (i: number, put: Put) => void): Shape {
  const positions = new Float32Array(n * 3);
  const colors = new Float32Array(n * 3);
  for (let i = 0; i < n; i++) {
    fill(i, (x, y, z, c) => {
      positions.set([x, y, z], i * 3);
      colors.set(c, i * 3);
    });
  }
  return { positions, colors, spin };
}

/** Deterministic pseudo-random, so a shape looks the same every time it is built. */
function seeded(seed: number): () => number {
  let s = (seed % 2147483646) + 1;
  return () => (s = (s * 16807) % 2147483647) / 2147483647;
}

/** Splits n into integer parts proportional to weights (parts always sum to n). */
function split(n: number, weights: number[]): number[] {
  const total = weights.reduce((a, b) => a + b, 0) || 1;
  const out = weights.map((w) => Math.floor((n * w) / total));
  out[out.length - 1] += n - out.reduce((a, b) => a + b, 0);
  return out;
}

/** Turns per-row scores in [0, 1] into bucket counts for histogram(). */
export function binScores(scores: number[], buckets = 10): number[] {
  const out = new Array<number>(buckets).fill(0);
  for (const v of scores) if (Number.isFinite(v)) out[Math.min(buckets - 1, Math.max(0, Math.floor(v * buckets)))]++;
  return out;
}

/* ------------------------------------------------------------------ shape builders */

export const sphere = (): ShapeFactory => (n, p) =>
  make(n, true, (i, put) => {
    const ga = i * 2.399963, y = 1 - (2 * (i + 0.5)) / n, r = Math.sqrt(1 - y * y);
    put(Math.cos(ga) * r, y, Math.sin(ga) * r, p.gold);
  });

export const cube = (): ShapeFactory => (n, p) =>
  make(n, true, (i, put) => {
    const a = (((i * 0.618034) % 1) * 2 - 1) * 0.75, b = (((i * 0.754878) % 1) * 2 - 1) * 0.75;
    const f = i % 6, q = f % 2 ? -0.75 : 0.75;
    if (f < 2) put(a, b, q, p.gold); else if (f < 4) put(q, a, b, p.gold); else put(a, q, b, p.gold);
  });

/** A KPI's history as a ribbon of four strands. */
export const ribbon = (series: number[]): ShapeFactory => (n, p) => {
  const s = series.length > 1 ? series : [series[0] ?? 0, series[0] ?? 0];
  const mn = Math.min(...s), mx = Math.max(...s), per = Math.ceil(n / 4);
  return make(n, false, (i, put) => {
    const t = Math.floor(i / 4) / Math.max(1, per - 1), u = t * (s.length - 1);
    const j = Math.min(s.length - 2, Math.floor(u)), v = s[j] + (s[j + 1] - s[j]) * (u - j);
    put(t * 2 - 1, 0.55 - ((v - mn) / (mx - mn || 1)) * 1.1, ((i % 4) - 1.5) * 0.17, p.gold);
  });
};

/**
 * Score distribution as 3D bars. bins[j] counts scores in bucket j of [0, 1].
 * Bucket colour comes from its centre: below `review` = fail, below `pass` = review, else pass.
 */
export const histogram = (bins: number[], thresholds = { review: 0.5, pass: 0.8 }): ShapeFactory => (n, p) => {
  const k = Math.max(1, bins.length), total = bins.reduce((a, b) => a + b, 0) || 1, max = Math.max(...bins, 1);
  const counts = split(n, bins.map((v) => 0.6 / k + (0.4 * v) / total)), bw = 1.8 / k, r = seeded(bins.length * 31 + total);
  const out = make(n, false, () => undefined);
  let i = 0;
  counts.forEach((cnt, j) => {
    const centre = (j + 0.5) / k, h = 0.12 + (bins[j] / max) * 1.3, top = 0.7 - h, x0 = -0.9 + (j + 0.5) * bw, hw = bw * 0.35;
    const c = centre < thresholds.review ? p.fail : centre < thresholds.pass ? p.review : p.pass;
    for (let m = 0; m < cnt; m++, i++) {
      let x: number, y: number, z: number;
      if (m % 5 < 3) { const e = m % 4; x = x0 + (e & 1 ? hw : -hw); y = top + r() * h; z = e & 2 ? 0.13 : -0.13; }
      else { x = x0 + (r() - 0.5) * hw * 2; y = top; z = (r() - 0.5) * 0.26; }
      out.positions.set([x, y, z], i * 3);
      out.colors.set(c, i * 3);
    }
  });
  return out;
};

/** Model comparison: one column per model (2–5), score 0..1; the best model is gold. */
export const columns = (scores: number[]): ShapeFactory => (n, p) => {
  const k = Math.max(1, scores.length), best = scores.indexOf(Math.max(...scores)), counts = split(n, scores.map(() => 1)), r = seeded(k * 97);
  const out = make(n, false, () => undefined);
  let i = 0;
  counts.forEach((cnt, j) => {
    const x0 = k === 1 ? 0 : -0.8 + (j * 1.6) / (k - 1), h = 0.15 + Math.max(0, Math.min(1, scores[j])) * 1.3, top = 0.7 - h;
    const c = j === best ? p.gold : p.ink;
    for (let m = 0; m < cnt; m++, i++) {
      const e = m % 4, edge = m % 3 !== 2;
      out.positions.set(edge ? [x0 + (e & 1 ? 0.11 : -0.11), top + r() * h, e & 2 ? 0.11 : -0.11] : [x0 + (r() - 0.5) * 0.22, top, (r() - 0.5) * 0.22], i * 3);
      out.colors.set(c, i * 3);
    }
  });
  return out;
};

/** A dataset as a stack of sheets (3–10 layers, more rows → more layers). */
export const sheets = (rowCount: number): ShapeFactory => (n, p) => {
  const layers = Math.max(3, Math.min(10, Math.round(Math.log2(Math.max(2, rowCount))))), r = seeded(rowCount + 7);
  return make(n, true, (i, put) => {
    const l = i % layers, y = 0.6 - (l * 1.2) / (layers - 1), edge = r() < 0.55;
    let x = (r() - 0.5) * 1.6, z = (r() - 0.5) * 1.0;
    if (edge) { if (r() < 0.5) x = x < 0 ? -0.8 : 0.8; else z = z < 0 ? -0.5 : 0.5; }
    put(x, y, z, l === 0 ? p.gold : p.ink);
  });
};

export interface Span { start: number; duration: number; depth: number }

/** A trace as a waterfall: one bar per span, x = time, y = depth. */
export const waterfall = (spans: Span[]): ShapeFactory => (n, p) => {
  const list = spans.length ? spans : [{ start: 0, duration: 1, depth: 0 }];
  const t0 = Math.min(...list.map((s) => s.start)), t1 = Math.max(...list.map((s) => s.start + s.duration)), span = t1 - t0 || 1;
  const maxDepth = Math.max(1, ...list.map((s) => s.depth)), counts = split(n, list.map((s) => 0.3 + s.duration / span)), r = seeded(list.length * 13);
  const out = make(n, false, () => undefined);
  let i = 0;
  counts.forEach((cnt, j) => {
    const s = list[j], x0 = -1 + ((s.start - t0) / span) * 2, w = Math.max(0.03, (s.duration / span) * 2), y = -0.75 + (s.depth / maxDepth) * 1.5;
    for (let m = 0; m < cnt; m++, i++) {
      out.positions.set([x0 + r() * w, y + (r() - 0.5) * 0.08, (r() - 0.5) * 0.18], i * 3);
      out.colors.set(s.depth === 0 ? p.ink : p.gold, i * 3);
    }
  });
  return out;
};

/** Prompt versions as a double helix, one turn per version (1–8 turns). */
export const helix = (turns: number): ShapeFactory => (n, p) => {
  const tw = Math.max(1, Math.min(8, turns));
  return make(n, true, (i, put) => {
    const t = Math.floor(i / 2) / Math.ceil(n / 2), a = t * tw * Math.PI * 2 + (i % 2) * Math.PI;
    put(Math.cos(a) * 0.5, t * 2 - 1, Math.sin(a) * 0.5, i % 2 ? p.ink : p.gold);
  });
};

/** The Studio "Angle" logo: two vectors and the angle between them. Used as the fallback. */
export const angle = (): ShapeFactory => (n, p) => {
  const r = seeded(42);
  return make(n, false, (i, put) => {
    const t = i / n, z = (r() - 0.5) * 0.08;
    if (t < 0.4) put(-0.9 + (t / 0.4) * 1.9, 0.6, z, p.ink);
    else if (t < 0.78) { const u = (t - 0.4) / 0.38; put(-0.9 + u * 1.25, 0.6 - u * 1.32, z, p.gold); }
    else { const g = ((t - 0.78) / 0.22) * 0.81; put(-0.9 + Math.cos(g) * 0.6, 0.6 - Math.sin(g) * 0.6, z, p.gold); }
  });
};

/* ------------------------------------------------------------------ the cloud */

interface View { cx: number; cy: number; s: number; spin: number; osc: number }

interface Morph {
  from: Float32Array;
  fromC: Float32Array;
  to: Shape;
  v0: View;
  ry0: number;
  ryT: number;
  t0: number;
  dur: number;
}

export interface MorphOptions {
  /** Centre the shape on this element (a reserved "scene slot" in the page header). */
  anchor?: RefObject<HTMLElement | null> | null;
  /** Location key of the page asking; used by the automatic fallback. */
  key?: string;
  /** Morph length in ms. Default 1300 (matches the parallel slide). */
  duration?: number;
}

const TAU = Math.PI * 2;
const eio = (t: number) => (t < 0.5 ? 4 * t * t * t : 1 - (2 - 2 * t) ** 3 / 2);
const clamp01 = (v: number) => (v < 0 ? 0 : v > 1 ? 1 : v);
const reducedMotion = () => typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

class PointCloud {
  palette: Palette = PALETTE;
  lastKey: string | null = null;
  private n = 540;
  private pos = new Float32Array(0);
  private col = new Float32Array(0);
  private delay = new Float32Array(0);
  private canvas: HTMLCanvasElement | null = null;
  private ctx: CanvasRenderingContext2D | null = null;
  private raf = 0;
  private last = 0;
  private time = 0;
  private ry = 0;
  private dpr = 1;
  private view: View = { cx: 0, cy: 0, s: 1, spin: 1, osc: 0 };
  private anchor: RefObject<HTMLElement | null> | null = null;
  private morph: Morph | null = null;
  private pending: { factory: ShapeFactory; opts: MorphOptions } | null = null;

  attach(canvas: HTMLCanvasElement, n: number): void {
    this.canvas = canvas;
    this.ctx = canvas.getContext('2d');
    if (n !== this.n || this.pos.length === 0) {
      this.n = n;
      const start = sphere()(n, this.palette);
      this.pos = start.positions.slice();
      this.col = start.colors.slice();
      const r = seeded(n);
      this.delay = new Float32Array(n).map(() => r() * 0.3);
    }
    const t = this.target();
    Object.assign(this.view, { cx: t.cx, cy: t.cy, s: t.s });
    document.addEventListener('visibilitychange', this.onVisibility);
    this.start();
    if (this.pending) { const p = this.pending; this.pending = null; this.morphTo(p.factory, p.opts); }
  }

  detach(): void {
    cancelAnimationFrame(this.raf);
    document.removeEventListener('visibilitychange', this.onVisibility);
    this.canvas = null;
    this.ctx = null;
  }

  morphTo(factory: ShapeFactory, opts: MorphOptions = {}): void {
    if (opts.key) this.lastKey = opts.key;
    if (!this.canvas) { this.pending = { factory, opts }; return; } // page effect ran before the canvas attached
    const to = factory(this.n, this.palette);
    this.anchor = opts.anchor ?? null;
    if (reducedMotion()) {
      this.pos.set(to.positions);
      this.col.set(to.colors);
      this.view.spin = to.spin ? 1 : 0;
      this.view.osc = 0;
      this.morph = null;
      return;
    }
    const ry0 = this.ry;
    this.morph = {
      from: this.pos.slice(),
      fromC: this.col.slice(),
      to,
      v0: { ...this.view },
      ry0,
      // data shapes land facing the viewer; spinning shapes make a half turn on the way
      ryT: to.spin ? ry0 + Math.PI : Math.ceil((ry0 + Math.PI / 2) / TAU) * TAU,
      t0: performance.now(),
      dur: opts.duration ?? 1300,
    };
  }

  private onVisibility = () => (document.hidden ? cancelAnimationFrame(this.raf) : this.start());

  private start(): void {
    cancelAnimationFrame(this.raf);
    this.last = 0;
    this.raf = requestAnimationFrame(this.frame);
  }

  private target(): { cx: number; cy: number; s: number } {
    const c = this.canvas;
    if (!c) return { cx: 0, cy: 0, s: 1 };
    const w = c.clientWidth, h = c.clientHeight, el = this.anchor?.current;
    if (el) {
      const a = el.getBoundingClientRect(), b = c.getBoundingClientRect();
      return { cx: a.left - b.left + a.width / 2, cy: a.top - b.top + a.height / 2, s: Math.min(a.width, a.height) * 0.45 };
    }
    return { cx: w * 0.8, cy: h * 0.17, s: Math.min(w, h) * 0.13 };
  }

  private frame = (now: number): void => {
    const c = this.canvas, g = this.ctx;
    if (!c || !g) return;
    const dt = this.last ? Math.min(50, now - this.last) : 16;
    this.last = now;
    const still = reducedMotion();
    if (!still) this.time += dt;

    const d = Math.min(window.devicePixelRatio || 1, 2), w = c.clientWidth, h = c.clientHeight;
    if (c.width !== Math.round(w * d) || c.height !== Math.round(h * d) || d !== this.dpr) {
      this.dpr = d;
      c.width = Math.round(w * d);
      c.height = Math.round(h * d);
    }

    const t = this.target(), m = this.morph, v = this.view;
    if (m) {
      const k = Math.min(1, (now - m.t0) / m.dur), E = eio(k), P = this.pos, C = this.col, A = m.from, AC = m.fromC, B = m.to.positions, BC = m.to.colors;
      for (let i = 0; i < this.n; i++) {
        const kk = eio(clamp01((k - this.delay[i]) / 0.7));
        for (let j = 0; j < 3; j++) {
          const q = i * 3 + j;
          P[q] = A[q] + (B[q] - A[q]) * kk;
          C[q] = AC[q] + (BC[q] - AC[q]) * kk;
        }
      }
      const spin = m.to.spin ? 1 : 0;
      v.cx = m.v0.cx + (t.cx - m.v0.cx) * E;
      v.cy = m.v0.cy + (t.cy - m.v0.cy) * E;
      v.s = m.v0.s + (t.s - m.v0.s) * E;
      v.spin = m.v0.spin + (spin - m.v0.spin) * E;
      v.osc = m.v0.osc + (1 - spin - m.v0.osc) * E;
      this.ry = m.ry0 + (m.ryT - m.ry0) * E;
      if (k >= 1) this.morph = null;
    } else {
      Object.assign(v, { cx: t.cx, cy: t.cy, s: t.s }); // follows the anchor while the page scrolls
      if (!still) this.ry += dt * 0.00035 * v.spin;
    }

    g.setTransform(d, 0, 0, d, 0, 0);
    g.clearRect(0, 0, w, h);
    const a = this.ry + v.osc * Math.sin(this.time * 0.0006) * 0.55, ca = Math.cos(a), sa = Math.sin(a), cb = Math.cos(0.32), sb = Math.sin(0.32);
    const ps = Math.min(1.6, Math.max(0.8, v.s / 100));
    let lr = -1, lg = -1, lb = -1;
    for (let i = 0; i < this.n; i++) {
      const x = this.pos[i * 3], y = this.pos[i * 3 + 1], z = this.pos[i * 3 + 2];
      const X = x * ca - z * sa, Z1 = x * sa + z * ca, Y = y * cb - Z1 * sb, Z = y * sb + Z1 * cb, f = 2.6 / (2.6 + Z), r = (1.3 + (1 - Z) * 1.1) * f * ps;
      const R = this.col[i * 3] | 0, G = this.col[i * 3 + 1] | 0, B = this.col[i * 3 + 2] | 0;
      if (R !== lr || G !== lg || B !== lb) { g.fillStyle = `rgb(${R},${G},${B})`; lr = R; lg = G; lb = B; }
      g.globalAlpha = 0.25 + (0.6 * (1 - Z)) / 2;
      g.fillRect(v.cx + X * v.s * f - r / 2, v.cy + Y * v.s * f - r / 2, r, r);
    }
    g.globalAlpha = 1;
    this.raf = requestAnimationFrame(this.frame);
  };
}

/** The one cloud for the app. */
export const cloud = new PointCloud();

/* ------------------------------------------------------------------ React bindings */

/** Render once, behind the page content (StudioTransitions already does this). */
export function PointCloudCanvas({ points = 540, style }: { points?: number; style?: CSSProperties }) {
  const ref = useRef<HTMLCanvasElement>(null);
  useEffect(() => {
    const c = ref.current;
    if (!c) return;
    cloud.attach(c, points);
    return () => cloud.detach();
  }, [points]);
  return (
    <canvas
      ref={ref}
      aria-hidden="true"
      style={{ position: 'absolute', inset: 0, width: '100%', height: '100%', pointerEvents: 'none', zIndex: 0, ...style }}
    />
  );
}

/**
 * Call in a page to choose its background shape. Re-runs when deps change or the route changes.
 *
 *   const slot = useRef<HTMLDivElement>(null);[pointCloud.tsx](https://github.com/user-attachments/files/36258953/pointCloud.tsx)[StudioTransitions.tsx](https://github.com/user-attachments/files/36258954/StudioTransitions.tsx)

 *   useSceneShape(histogram(run.scoreBins), [run.id], { anchor: slot });
 *   ...
 *   <div ref={slot} className="h-40 w-64 shrink-0" aria-hidden />   // empty space in the header
 */
export function useSceneShape(factory: ShapeFactory, deps: DependencyList, opts: { anchor?: RefObject<HTMLElement | null> } = {}): void {
  const { key } = useLocation();
  useEffect(() => {
    cloud.morphTo(factory, { anchor: opts.anchor ?? null, key });
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [...deps, key]);
}"


[index.ts](https://github.com/user-attachments/files/36258952/index.ts)


