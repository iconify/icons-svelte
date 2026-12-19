<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r9da3qbvt.css';
import '../../css/l/ljtrztbdy.css';
import '../../css/i/if_4z2bqa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r9da3qbvt"/><path class="ljtrztbdy"/><path class="if_4z2bqa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-time-bulk" {...props}></Icon>
