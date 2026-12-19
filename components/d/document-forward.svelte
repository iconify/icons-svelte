<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o2rrj0bta.css';
import '../../css/v/vrqe1fbxi.css';
import '../../css/n/noyz8j3kg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o2rrj0bta"/><path class="vrqe1fbxi"/><path class="noyz8j3kg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-forward" {...props}></Icon>
