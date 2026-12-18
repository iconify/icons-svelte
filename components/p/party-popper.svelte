<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/x3rndhn6h.css';
import '../../css/u/uu5ni6bsi.css';
import '../../css/t/tru59ob9u.css';
import '../../css/p/pfwztuqce.css';
import '../../css/y/ym1xqwsbn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x3rndhn6h"/><path class="uu5ni6bsi"/><line x1="16.5" x2="19.5" y1="10" y2="8.5"/><circle class="tru59ob9u"/><circle class="pfwztuqce"/><circle class="ym1xqwsbn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:party-popper" {...props}></Icon>
