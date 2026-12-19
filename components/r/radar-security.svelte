<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u1_1ghp_l.css';
import '../../css/o/oh4mirbli.css';
import '../../css/o/o77615sih.css';
import '../../css/p/pttysqb4g.css';
import '../../css/y/yvktv7kuk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u1_1ghp_l"/><path class="oh4mirbli"/><path class="o77615sih"/><path class="pttysqb4g"/><path class="yvktv7kuk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:radar-security" {...props}></Icon>
