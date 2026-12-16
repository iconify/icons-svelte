<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/yqnhe5btf.css';
import '../../css/a/ave7b2bzu.css';
import '../../css/s/s-t0kccmo.css';
import '../../css/i/ieqw1sidb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k yqnhe5btf"/><path class="ave7b2bzu wm-a"/><path class="s-t0kccmo wm-k"/><path class="ieqw1sidb wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:dolphin-sketch" {...props}></Icon>
