<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fh965sjux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fh965sjux"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:corner-left-down" {...props}></Icon>
