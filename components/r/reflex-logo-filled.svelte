<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xo4bpwbkh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xo4bpwbkh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:reflex-logo-filled" {...props}></Icon>
