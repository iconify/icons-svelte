<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kgj-2cc9w.css';
import '../../css/h/hpq9hoiip.css';
import '../../css/z/zo8iznb3n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kgj-2cc9w"/><path class="hpq9hoiip"/><path class="zo8iznb3n"/><path class="kgj-2cc9w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:receipt-turkish-lira-duotone" {...props}></Icon>
