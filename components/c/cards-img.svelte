<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f78_vczaf.css';
import '../../css/u/uo0zprt8n.css';
import '../../css/a/afy0j17ha.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f78_vczaf"/><path class="uo0zprt8n"/><path class="afy0j17ha"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cards-img" {...props}></Icon>
