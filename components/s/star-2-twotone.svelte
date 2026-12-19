<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f1g13ibya.css';
import '../../css/q/q76o1ac2q.css';
import '../../css/n/nba-v9b9x.css';
import '../../css/r/r27y7qcgm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f1g13ibya"/><path class="q76o1ac2q"/><path class="nba-v9b9x"/><path class="r27y7qcgm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:star-2-twotone" {...props}></Icon>
