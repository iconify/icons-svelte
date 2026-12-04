<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mml0goiun.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mml0goiun"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:prusa-core-indx" {...props}></Icon>
