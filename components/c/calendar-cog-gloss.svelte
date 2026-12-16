<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f5t_z2b-u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f5t_z2b-u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:calendar-cog-gloss" {...props}></Icon>
