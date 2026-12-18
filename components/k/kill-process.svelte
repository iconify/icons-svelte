<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dojni1e9r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dojni1e9r"/><line x1="2.5" x2="21.5" y1="8" y2="8"/><line x1="9.5" x2="14.5" y1="11.75" y2="16.75"/><line x1="14.5" x2="9.5" y1="11.75" y2="16.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:kill-process" {...props}></Icon>
