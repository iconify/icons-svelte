<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cecog3b-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cecog3b-l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:aisdk" {...props}></Icon>
