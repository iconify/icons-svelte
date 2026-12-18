<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q7f2s_bfv.css';
import '../../css/z/z_-rt32ak.css';
import '../../css/i/i59y_8zxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q7f2s_bfv"/><path class="z_-rt32ak"/><path class="i59y_8zxr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:volume-two-solid" {...props}></Icon>
