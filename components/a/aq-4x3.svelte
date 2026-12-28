<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vgfnrcc8l.css';
import '../../css/o/ol6en6bim.css';
import '../../css/x/xjsfynbtp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="vgfnrcc8l"/><path class="ol6en6bim"/><path transform="matrix(.96688 0 0 .96774 -24.2 -6.3)" class="xjsfynbtp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:aq-4x3" {...props}></Icon>
