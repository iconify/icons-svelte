<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/czmon4bgq.css';
import '../../css/i/i-jjsgbfk.css';
import '../../css/r/ry9nf5bxs.css';
import '../../css/r/ru30sudvy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="czmon4bgq"/><path class="i-jjsgbfk"/><circle class="ry9nf5bxs"/><path class="ru30sudvy"/><line x1="7.5" x2="12" y1="11.5" y2="11.5"/><line x1="7.5" x2="9.5" y1="15" y2="15"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:invoice-check" {...props}></Icon>
