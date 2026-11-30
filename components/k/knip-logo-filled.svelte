<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yb4snbcfj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yb4snbcfj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:knip-logo-filled" {...props}></Icon>
