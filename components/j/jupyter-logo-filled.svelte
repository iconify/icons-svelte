<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vip5y63oi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vip5y63oi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:jupyter-logo-filled" {...props}></Icon>
