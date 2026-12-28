<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q-afonb4l.css';
import '../../css/n/nakvj-b_m.css';
import '../../css/c/covgrc7ct.css';
import '../../css/e/edj0wgf1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="q-afonb4l"/><path class="nakvj-b_m"/><path class="covgrc7ct"/><path class="edj0wgf1r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:tl-1x1" {...props}></Icon>
