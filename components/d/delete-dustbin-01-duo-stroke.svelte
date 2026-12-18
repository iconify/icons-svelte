<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/alubmebhz.css';
import '../../css/c/c2g5y3ddi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="alubmebhz"/><path class="c2g5y3ddi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:delete-dustbin-01-duo-stroke" {...props}></Icon>
