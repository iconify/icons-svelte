<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ks5-gh8jv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ks5-gh8jv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:utility-trailer-solid" {...props}></Icon>
