<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h3xfv2dgd.css';
import '../../css/z/zk19u0bsd.css';
import '../../css/b/bt7v1bbzz.css';
import '../../css/l/lvaylwpxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="h3xfv2dgd"/><path class="zk19u0bsd"/><path class="bt7v1bbzz"/><path class="lvaylwpxr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:kcl" {...props}></Icon>
