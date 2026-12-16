<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/cwkk-pgnr.css';
import '../../css/j/j---ejbcs.css';
import '../../css/j/jfb-yjbgw.css';
import '../../css/q/qaz17vbsh.css';
import '../../css/c/cqp11e53i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="cwkk-pgnr wm-k"/><path class="j---ejbcs wm-shadow"/><path class="jfb-yjbgw wm-k"/><path class="qaz17vbsh wm-k"/><path class="cqp11e53i wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:book-heart-engrave" {...props}></Icon>
