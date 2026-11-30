<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xvl6_w0ik.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xvl6_w0ik"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vault-logo" {...props}></Icon>
