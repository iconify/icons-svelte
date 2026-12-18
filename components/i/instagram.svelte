<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sxh27dvub.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sxh27dvub"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:instagram" {...props}></Icon>
