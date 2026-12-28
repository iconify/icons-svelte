<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c02s6ybnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c02s6ybnu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:book-x" {...props}></Icon>
