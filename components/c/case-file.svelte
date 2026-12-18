<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dhqsu6bad.css';
import '../../css/c/cwanqab8m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dhqsu6bad"/><line x1="4.5" x2="19.5" y1="8.5" y2="8.5"/><rect class="cwanqab8m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:case-file" {...props}></Icon>
