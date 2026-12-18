<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n0q6hxm5h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n0q6hxm5h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:moon" {...props}></Icon>
