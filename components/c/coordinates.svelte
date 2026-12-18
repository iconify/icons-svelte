<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u2053lqba.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u2053lqba"/><line x1="6.25" x2="8" y1="10.75" y2="10.75"/><line x1="10.25" x2="12" y1="10.75" y2="10.75"/><line x1="15" x2="15" y1="13.75" y2="15.25"/><line x1="15" x2="15" y1="17.5" y2="18"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coordinates" {...props}></Icon>
