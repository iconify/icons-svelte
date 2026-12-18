<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c7q9cg9gy.css';
import '../../css/l/l96uu5bcm.css';
import '../../css/l/lyit6qvbl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="c7q9cg9gy"/><path class="l96uu5bcm"/><rect class="lyit6qvbl"/><line x1="16.25" x2="16.25" y1="8.5" y2="11"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:person-carrying" {...props}></Icon>
