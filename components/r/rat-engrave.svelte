<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/n/nvznhrbup.css';
import '../../css/d/dgubouvby.css';
import '../../css/r/r624idboy.css';
import '../../css/t/temlpym5d.css';
import '../../css/d/d0dcecbsg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="nvznhrbup wm-k"/><path class="dgubouvby wm-a"/><path class="r624idboy wm-shadow"/><path class="temlpym5d wm-k"/><path class="d0dcecbsg wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:rat-engrave" {...props}></Icon>
