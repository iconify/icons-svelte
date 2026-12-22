<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/w/wbni4d_bb.css';
import '../../css/a/aykwz1buo.css';
import '../../css/f/f6p7rebpw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="wbni4d_bb"/><path class="aykwz1buo"/><path class="f6p7rebpw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:badge-alert" {...props}></Icon>
