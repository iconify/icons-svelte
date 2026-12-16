<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/kwnllx_tb.css';
import '../../css/p/pocq2zo9t.css';
import '../../css/d/dcc_asbph.css';
import '../../css/c/c5vwprbpz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="kwnllx_tb wm-a"/><path class="pocq2zo9t wm-k"/><path class="dcc_asbph wm-a"/><path class="c5vwprbpz wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:kanban-sketch" {...props}></Icon>
