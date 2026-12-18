<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgs63sbkq.css';
import '../../css/y/ytopibb5c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jgs63sbkq"/><circle class="ytopibb5c"/><line x1="8.75" x2="10.25" y1="5" y2="9.25"/><line x1="15.25" x2="13.75" y1="5" y2="9.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:oyster" {...props}></Icon>
