<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u-22n9bco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u-22n9bco"/><line x1="12.75" x2="15.25" y1="11" y2="8.5"/><line x1="14.75" x2="17.75" y1="12.5" y2="9.5"/><line x1="3.75" x2="3.75" y1="5" y2="20"/><line x1="3.75" x2="9.5" y1="12.75" y2="12.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:side-mirror" {...props}></Icon>
