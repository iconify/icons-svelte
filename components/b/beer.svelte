<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gx6a8vqll.css';
import '../../css/y/y2hrmbc6a.css';
import '../../css/g/g4o02hbmf.css';
import '../../css/w/wflm7cb-d.css';
import '../../css/d/d5nhlbcuy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gx6a8vqll"/><path class="y2hrmbc6a"/><path class="g4o02hbmf"/><path class="wflm7cb-d"/><path class="d5nhlbcuy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:beer" {...props}></Icon>
