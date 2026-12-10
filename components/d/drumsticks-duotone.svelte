<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a_d3evbxw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="a_d3evbxw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:drumsticks-duotone" {...props}></Icon>
