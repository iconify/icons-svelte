<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bg-ysixhx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bg-ysixhx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fedora-logo" {...props}></Icon>
