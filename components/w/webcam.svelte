<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/is50_kbwq.css';
import '../../css/d/d3jhe5bxu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="is50_kbwq"/><circle class="d3jhe5bxu"/><line x1="12" x2="12" y1="17" y2="20.5"/><line x1="8" x2="16" y1="20.5" y2="20.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:webcam" {...props}></Icon>
