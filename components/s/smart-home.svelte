<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_sq-m28l.css';
import '../../css/p/pc60mpb-p.css';
import '../../css/e/e8xzpy16i.css';
import '../../css/w/wx07gjntp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l_sq-m28l"/><path class="pc60mpb-p"/><path class="e8xzpy16i"/><path class="wx07gjntp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:smart-home" {...props}></Icon>
