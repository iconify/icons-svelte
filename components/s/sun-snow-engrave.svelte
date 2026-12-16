<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/sqb3ljije.css';
import '../../css/x/xcmqjvbhu.css';
import '../../css/c/cv5arpbxt.css';
import '../../css/l/lpxvw23em.css';
import '../../css/c/c3vv9bbso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="sqb3ljije wm-k"/><path class="wm-a xcmqjvbhu"/><path class="cv5arpbxt wm-shadow"/><path class="lpxvw23em wm-k"/><path class="c3vv9bbso wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:sun-snow-engrave" {...props}></Icon>
