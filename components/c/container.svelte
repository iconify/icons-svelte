<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dmky40cbf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dmky40cbf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:container" {...props}></Icon>
