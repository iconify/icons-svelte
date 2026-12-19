<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dsgiclbbz.css';
import '../../css/y/y0pvo6ebn.css';
import '../../css/w/wppzehban.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dsgiclbbz"/><path class="y0pvo6ebn"/><path class="wppzehban"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-text-twotone" {...props}></Icon>
