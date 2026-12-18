<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rplulnbjg.css';
import '../../css/l/llp66obyn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rplulnbjg"/><line x1="3" x2="16" y1="12.5" y2="12.5"/><path class="llp66obyn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:window-restore" {...props}></Icon>
