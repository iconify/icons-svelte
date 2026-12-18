<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xftrecc6u.css';
import '../../css/d/dmmvkybgd.css';
import '../../css/t/t-_ro7xsc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xftrecc6u"/><path class="dmmvkybgd"/><line x1="12" x2="12" y1="6.5" y2="11"/><path class="t-_ro7xsc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:inbox-tray" {...props}></Icon>
