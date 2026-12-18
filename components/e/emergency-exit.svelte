<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/ktv68h6lx.css';
import '../../css/l/lmuf-cb2a.css';
import '../../css/c/c7bo1wb4p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ktv68h6lx"/><circle class="lmuf-cb2a"/><path class="c7bo1wb4p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:emergency-exit" {...props}></Icon>
