<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ky4gs08fh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ky4gs08fh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:netflix" {...props}></Icon>
