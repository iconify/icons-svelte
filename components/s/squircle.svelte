<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j1d2y1beg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j1d2y1beg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:squircle" {...props}></Icon>
