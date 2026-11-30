<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d11i84beg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d11i84beg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:letter-o" {...props}></Icon>
