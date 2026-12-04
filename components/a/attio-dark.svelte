<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f0vuet89i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":69,"height":56};
const content = `<path class="f0vuet89i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:attio-dark" {...props}></Icon>
