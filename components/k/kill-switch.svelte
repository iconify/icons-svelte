<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xazm0bcfe.css';
import '../../css/y/yitct_buo.css';
import '../../css/a/at_r8hs9a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xazm0bcfe"/><circle class="yitct_buo"/><path class="at_r8hs9a"/><line x1="16" x2="16" y1="8.5" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:kill-switch" {...props}></Icon>
