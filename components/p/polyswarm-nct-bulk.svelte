<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/v6so0ybxe.css';
import '../../css/y/yocdvhb1p.css';
import '../../css/c/cqj0owceq.css';
import '../../css/d/dzdjnbchr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="v6so0ybxe"/><path class="yocdvhb1p"/><path class="cqj0owceq"/><path class="dzdjnbchr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:polyswarm-nct-bulk" {...props}></Icon>
