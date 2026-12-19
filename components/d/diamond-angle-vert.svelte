<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o9bl6wblf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o9bl6wblf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-angle-vert" {...props}></Icon>
