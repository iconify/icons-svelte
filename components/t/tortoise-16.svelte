<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cxk9fgbrd.css';
import '../../css/s/s0x_det9s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="cxk9fgbrd"/><path clip-rule="evenodd" class="s0x_det9s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qlementine-icons:tortoise-16" {...props}></Icon>
