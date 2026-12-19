<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jui492bde.css';
import '../../css/m/maypgpb1e.css';
import '../../css/i/iwb-cqb_s.css';
import '../../css/u/u1vvggbza.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jui492bde"/><path class="maypgpb1e"/><path class="iwb-cqb_s"/><path class="u1vvggbza"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:book-twotone" {...props}></Icon>
