<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i3o0xwztz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i3o0xwztz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:moon" {...props}></Icon>
