<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ltay7fblz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ltay7fblz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:openvsx" {...props}></Icon>
