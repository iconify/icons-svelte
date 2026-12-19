<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nporhcc9l.css';
import '../../css/g/g6og2lb4m.css';
import '../../css/j/jrxwwdrxe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nporhcc9l"/><path class="g6og2lb4m"/><path class="jrxwwdrxe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-security" {...props}></Icon>
