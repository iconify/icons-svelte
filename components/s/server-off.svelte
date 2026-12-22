<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/i/i4rlqt1hk.css';
import '../../css/o/oz0ttl3au.css';
import '../../css/y/yw_48u-va.css';
import '../../css/z/z8-xs-b4p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="i4rlqt1hk"/><path class="oz0ttl3au"/><path class="yw_48u-va"/><path class="z8-xs-b4p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:server-off" {...props}></Icon>
