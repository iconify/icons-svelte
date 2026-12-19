<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bpn1rn1qx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bpn1rn1qx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:quote-up-circle-bold" {...props}></Icon>
