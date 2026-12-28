<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gv2b55bvv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gv2b55bvv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:wardrobe" {...props}></Icon>
