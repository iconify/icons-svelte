<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ucuh3q87s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ucuh3q87s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:star-sparkles" {...props}></Icon>
