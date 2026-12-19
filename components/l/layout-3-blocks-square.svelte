<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lcvh2bcoh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lcvh2bcoh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-3-blocks-square" {...props}></Icon>
