<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/szvj6fbrq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="szvj6fbrq"/><line x1="17.5" x2="21.25" y1="15" y2="10.25"/><line x1="9" x2="15.5" y1="13" y2="13"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:origami" {...props}></Icon>
