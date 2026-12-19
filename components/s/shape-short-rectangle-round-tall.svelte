<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zqkhjkl7l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zqkhjkl7l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-short-rectangle-round-tall" {...props}></Icon>
