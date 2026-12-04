<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o8px3hb-o.css';
import '../../css/z/zf1lt8bvw.css';
import '../../css/k/k3xkpopmq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="o8px3hb-o"/><path class="zf1lt8bvw"/><path class="k3xkpopmq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:goravel" {...props}></Icon>
