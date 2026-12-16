<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jx5jg4b3l.css';
import '../../css/q/q3wk2ubrw.css';
import '../../css/a/au4rkab0t.css';
import '../../css/n/nl01ywhlp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jx5jg4b3l"/><path class="q3wk2ubrw wm-k"/><path class="au4rkab0t wm-k"/><path class="nl01ywhlp wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shield-ban-sketch" {...props}></Icon>
