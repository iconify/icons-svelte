<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w-p0prlib.css';
import '../../css/q/q60rll86p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w-p0prlib"/><line x1="10.25" x2="13.75" y1="6.5" y2="6.5"/><path class="q60rll86p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wine-bottle" {...props}></Icon>
