<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/l/l-ytb91qx.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/c/cfu2lu2-k.css';
import '../../css/i/ihlf9lbkx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="l-ytb91qx"/><g class="n52mgrb1s"><path class="cfu2lu2-k"/><path class="ihlf9lbkx"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tag-cross-twotone" {...props}></Icon>
