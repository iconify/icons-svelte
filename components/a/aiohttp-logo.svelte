<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aoq66vb_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aoq66vb_b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:aiohttp-logo" {...props}></Icon>
