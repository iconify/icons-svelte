<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a08dc5bdr.css';
import '../../css/b/b5061ccii.css';
import '../../css/m/m4w18t1tv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="a08dc5bdr"/><path class="b5061ccii"/><line x1="19.25" x2="19.25" y1="4.5" y2="13"/><circle class="m4w18t1tv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:suspicious-activity" {...props}></Icon>
