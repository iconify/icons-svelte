<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zeal38-ih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":298,"height":92.321};
const content = `<path class="zeal38-ih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:time" {...props}></Icon>
