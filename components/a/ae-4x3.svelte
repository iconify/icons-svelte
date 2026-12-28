<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w3qyotkzp.css';
import '../../css/d/dwdj3_b_r.css';
import '../../css/r/r38kscbse.css';
import '../../css/l/ls420-bay.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="w3qyotkzp"/><path class="dwdj3_b_r"/><path class="r38kscbse"/><path class="ls420-bay"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ae-4x3" {...props}></Icon>
