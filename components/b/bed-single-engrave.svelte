<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/eesjbl89v.css';
import '../../css/m/mtkxlnlck.css';
import '../../css/l/lvk83nb7b.css';
import '../../css/q/qmnfak5sl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="eesjbl89v wm-k"/><path class="mtkxlnlck wm-shadow"/><path class="lvk83nb7b wm-k"/><path class="qmnfak5sl wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:bed-single-engrave" {...props}></Icon>
