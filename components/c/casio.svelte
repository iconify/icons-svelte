<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yilsdo17d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":298,"height":56.4};
const content = `<path class="yilsdo17d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:casio" {...props}></Icon>
