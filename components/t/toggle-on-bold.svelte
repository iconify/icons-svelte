<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lnewa3e3h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lnewa3e3h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:toggle-on-bold" {...props}></Icon>
