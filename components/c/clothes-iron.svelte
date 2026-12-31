<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/ptqyhlk3u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ptqyhlk3u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:clothes-iron" {...props}></Icon>
