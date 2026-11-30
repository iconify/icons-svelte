<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pyb3q052a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pyb3q052a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:tally-1" {...props}></Icon>
