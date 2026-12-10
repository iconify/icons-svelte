<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/e/eqfqgu3gf.css';
import '../../css/b/b1-ybdbrq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="eqfqgu3gf"/><path class="b1-ybdbrq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:gp-4x3" {...props}></Icon>
