<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e_rkp2w5o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e_rkp2w5o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrange-square-2-bold" {...props}></Icon>
