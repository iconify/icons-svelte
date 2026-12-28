<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/e/e6bi-eb6z.css';
import '../../css/j/j42l2o84p.css';
import '../../css/w/we4qjmg5k.css';
import '../../css/q/q2mi9sieb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="e6bi-eb6z"/><path class="j42l2o84p"/><path class="we4qjmg5k"/><path class="q2mi9sieb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:heatmap" {...props}></Icon>
