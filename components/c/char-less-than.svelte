<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ff8yxxb-e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ff8yxxb-e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-less-than" {...props}></Icon>
