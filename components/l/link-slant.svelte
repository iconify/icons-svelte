<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qs4kv_bex.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qs4kv_bex"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:link-slant" {...props}></Icon>
