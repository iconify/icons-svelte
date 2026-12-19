<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ihvcwj-3t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ihvcwj-3t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:underline" {...props}></Icon>
