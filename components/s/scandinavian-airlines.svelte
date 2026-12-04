<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yu_2m13ko.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":114,"height":40};
const content = `<path class="ungdsp5 yu_2m13ko"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:scandinavian-airlines" {...props}></Icon>
