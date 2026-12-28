<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dw5x57bsw.css';
import '../../css/x/xftlnoylv.css';
import '../../css/h/hqoydia0l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="dw5x57bsw"/><path class="xftlnoylv"/><path class="hqoydia0l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:tt-1x1" {...props}></Icon>
