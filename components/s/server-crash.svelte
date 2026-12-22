<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/n/nxcb7rblt.css';
import '../../css/d/duznpxbbn.css';
import '../../css/f/fiiw7wbkh.css';
import '../../css/t/t7189n4lq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="nxcb7rblt"/><path class="duznpxbbn"/><path class="fiiw7wbkh"/><path class="t7189n4lq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:server-crash" {...props}></Icon>
