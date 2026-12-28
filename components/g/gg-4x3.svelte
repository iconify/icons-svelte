<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/b/byr_s012a.css';
import '../../css/y/y3be85bnb.css';
import '../../css/w/wzlg6hxnl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="byr_s012a"/><path class="y3be85bnb"/><path class="wzlg6hxnl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:gg-4x3" {...props}></Icon>
