<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/p/p6_q2tz5p.css';
import '../../css/e/ew3okb-4p.css';
import '../../css/p/pku0mhbzs.css';
import '../../css/a/abw-qdbcq.css';
import '../../css/f/fowo-6w1j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="p6_q2tz5p"/><path class="ew3okb-4p"/><path class="pku0mhbzs"/><path class="abw-qdbcq"/><path class="fowo-6w1j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:task-square" {...props}></Icon>
