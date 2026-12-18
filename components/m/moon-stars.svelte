<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mzsz4_pty.css';
import '../../css/p/pvs352big.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mzsz4_pty"/><path class="pvs352big"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:moon-stars" {...props}></Icon>
