<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/u/udgt8jbvl.css';
import '../../css/d/dcnu9ccyf.css';
import '../../css/o/okcjb39hk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="udgt8jbvl"/><path class="dcnu9ccyf"/><path class="okcjb39hk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:speaker" {...props}></Icon>
