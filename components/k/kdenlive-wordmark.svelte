<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wmon0tabv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="wmon0tabv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:kdenlive-wordmark" {...props}></Icon>
