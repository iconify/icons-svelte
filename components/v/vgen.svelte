<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x-5hm1bgo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x-5hm1bgo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:vgen" {...props}></Icon>
