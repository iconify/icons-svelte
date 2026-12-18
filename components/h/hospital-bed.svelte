<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/reolukn5f.css';
import '../../css/t/tbv1ubc9c.css';
import '../../css/j/j1cmipagw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="reolukn5f"/><circle class="tbv1ubc9c"/><circle class="j1cmipagw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hospital-bed" {...props}></Icon>
