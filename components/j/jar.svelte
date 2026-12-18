<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/no1ofwbdw.css';
import '../../css/g/g-9w6l-1x.css';
import '../../css/s/stho8bcxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="no1ofwbdw"/><rect class="g-9w6l-1x"/><rect class="stho8bcxp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:jar" {...props}></Icon>
