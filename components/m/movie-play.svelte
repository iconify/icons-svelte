<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jncajpesr.css';
import '../../css/m/mgw4dob_b.css';
import '../../css/z/znr_uabbk.css';
import '../../css/o/oyym5lb_e.css';
import '../../css/s/sul8xtbfm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jncajpesr"/><path class="mgw4dob_b"/><path class="znr_uabbk"/><path class="oyym5lb_e"/><path class="sul8xtbfm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:movie-play" {...props}></Icon>
