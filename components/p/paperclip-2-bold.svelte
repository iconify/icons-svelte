<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ksay1zb0v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ksay1zb0v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:paperclip-2-bold" {...props}></Icon>
