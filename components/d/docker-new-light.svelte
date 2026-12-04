<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r70pcccyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":1252,"height":757.78};
const content = `<path class="r70pcccyp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:docker-new-light" {...props}></Icon>
