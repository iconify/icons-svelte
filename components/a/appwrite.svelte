<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x3r3exl6j.css';
import '../../css/x/x36svw8lp.css';
import '../../css/z/zht3w1lmd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24.5,"height":22};
const content = `<g class="x3r3exl6j"><path class="x36svw8lp"/><path class="zht3w1lmd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:appwrite" {...props}></Icon>
