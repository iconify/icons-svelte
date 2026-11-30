<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/q/qheotmmjp.css';
import '../../css/z/zopmz3bkh.css';
import '../../css/v/vh846bbpd.css';
import '../../css/z/zistk-b0s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVG9CjlbduK" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="qheotmmjp"/><path class="zopmz3bkh"/></mask><g mask="url(#SVG9CjlbduK)"><path class="vh846bbpd"/><path class="zistk-b0s"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-square-code-filled" {...props}></Icon>
