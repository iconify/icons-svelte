<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/h/hijprrbwc.css';
import '../../css/k/kev41-b3i.css';
import '../../css/w/w959qsbvf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="hijprrbwc"/><path class="kev41-b3i"/><path class="w959qsbvf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mail-favorite" {...props}></Icon>
