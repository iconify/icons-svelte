<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fgmj0ub3e.css';
import '../../css/s/sy5vvlbuu.css';
import '../../css/q/qkrtrqibz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fgmj0ub3e"/><path class="sy5vvlbuu"/><path class="qkrtrqibz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:lamp-charge-broken" {...props}></Icon>
