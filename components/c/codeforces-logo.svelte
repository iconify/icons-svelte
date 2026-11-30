<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jz1a87z9n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jz1a87z9n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codeforces-logo" {...props}></Icon>
