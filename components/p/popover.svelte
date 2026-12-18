<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rj-fbyb4g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rj-fbyb4g"/><line x1="6.5" x2="17.5" y1="10" y2="10"/><line x1="6.5" x2="17.5" y1="13.5" y2="13.5"/><line x1="6.5" x2="13.5" y1="17" y2="17"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:popover" {...props}></Icon>
