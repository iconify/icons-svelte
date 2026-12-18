<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xfy1woopk.css';
import '../../css/y/yeomeybhi.css';
import '../../css/n/nz1-9nbfa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xfy1woopk"/><circle class="yeomeybhi"/><path class="nz1-9nbfa"/><line x1="16.5" x2="16.5" y1="3.25" y2="13.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hair-dryer" {...props}></Icon>
