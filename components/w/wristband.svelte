<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vrra-6byc.css';
import '../../css/c/c3o9ys13d.css';
import '../../css/n/nt9hkqb4b.css';
import '../../css/x/xobt_shhi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vrra-6byc"/><path class="c3o9ys13d"/><rect class="nt9hkqb4b"/><path class="xobt_shhi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wristband" {...props}></Icon>
