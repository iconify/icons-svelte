<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/h/hffwwyugn.css';
import '../../css/s/srw6wtwst.css';
import '../../css/o/olgb_3o_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="hffwwyugn"/><path class="srw6wtwst"/><path class="olgb_3o_b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:sg-4x3" {...props}></Icon>
