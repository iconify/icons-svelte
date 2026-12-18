<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wia_wkb8t.css';
import '../../css/o/ons53cb4g.css';
import '../../css/p/pagfd4bvg.css';
import '../../css/b/b7x_ohb9z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wia_wkb8t"/><line x1="12" x2="12" y1="5" y2="19"/><circle class="ons53cb4g"/><circle class="pagfd4bvg"/><circle class="b7x_ohb9z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ice-rink" {...props}></Icon>
