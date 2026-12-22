<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/o/ol7rc7b9x.css';
import '../../css/s/sf-xupbgf.css';
import '../../css/l/lmsal3gty.css';
import '../../css/h/hmi_4e-8u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="ol7rc7b9x"/><path class="sf-xupbgf"/><path class="lmsal3gty"/><path class="hmi_4e-8u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:user-search" {...props}></Icon>
