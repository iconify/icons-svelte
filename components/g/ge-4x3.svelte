<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/z/zjiwecbao.css';
import '../../css/y/ys7y4bbqn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="zjiwecbao"/><path class="ys7y4bbqn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ge-4x3" {...props}></Icon>
