<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ip1obgbcd.css';
import '../../css/a/aqhok2bbj.css';
import '../../css/g/gfhak7blg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ip1obgbcd"/><circle class="aqhok2bbj"/><path class="gfhak7blg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:at" {...props}></Icon>
