<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gx8ok_25f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="gx8ok_25f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:attricat-light" {...props}></Icon>
