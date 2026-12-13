<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ydt-ugs4f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":199,"height":53};
const content = `<path clip-rule="evenodd" class="ydt-ugs4f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:catia" {...props}></Icon>
