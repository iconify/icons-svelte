<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bpy784h0m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="bpy784h0m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:etcd" {...props}></Icon>
