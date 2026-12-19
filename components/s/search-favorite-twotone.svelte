<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iaras6but.css';
import '../../css/f/fn9p61bsv.css';
import '../../css/u/u88txmbwk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iaras6but"/><path class="fn9p61bsv"/><path class="u88txmbwk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-favorite-twotone" {...props}></Icon>
