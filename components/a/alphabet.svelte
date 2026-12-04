<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g613_70yb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":297,"height":72};
const content = `<path class="g613_70yb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:alphabet" {...props}></Icon>
