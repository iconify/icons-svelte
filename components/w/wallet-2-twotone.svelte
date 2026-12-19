<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/t0jv1k65j.css';
import '../../css/d/dc5vknbtb.css';
import '../../css/x/xnw7m8b2i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t0jv1k65j"/><path class="dc5vknbtb"/><path class="xnw7m8b2i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-2-twotone" {...props}></Icon>
