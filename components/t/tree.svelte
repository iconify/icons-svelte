<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s262rl-xi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s262rl-xi"/><line x1="12" x2="12" y1="21.25" y2="11.5"/><line x1="12" x2="9.75" y1="15.5" y2="13.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tree" {...props}></Icon>
