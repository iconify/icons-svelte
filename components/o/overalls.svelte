<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a407psbyu.css';
import '../../css/m/myioyvw6t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="8" x2="8" y1="3" y2="8.5"/><line x1="16" x2="16" y1="3" y2="8.5"/><path class="a407psbyu"/><path class="myioyvw6t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:overalls" {...props}></Icon>
