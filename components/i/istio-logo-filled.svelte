<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e18kdxb8j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e18kdxb8j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:istio-logo-filled" {...props}></Icon>
