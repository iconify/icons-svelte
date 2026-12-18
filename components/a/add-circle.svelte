<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pm1ax2bjn.css';
import '../../css/t/tokx6ighc.css';
import '../../css/n/nqdrw-bsa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pm1ax2bjn"/><path class="tokx6ighc"/><path class="nqdrw-bsa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:add-circle" {...props}></Icon>
