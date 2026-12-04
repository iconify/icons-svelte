<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jcx3lscph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":1252,"height":757.78};
const content = `<path class="jcx3lscph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:docker-new-dark" {...props}></Icon>
