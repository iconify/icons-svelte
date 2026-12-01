<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tf4zx1bcl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tf4zx1bcl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:lens-concave-filled" {...props}></Icon>
