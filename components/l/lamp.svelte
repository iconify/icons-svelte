<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/h/hj8i71fjm.css';
import '../../css/f/f7syx94iu.css';
import '../../css/x/x_7-iwawr.css';
import '../../css/k/kx-7x-bxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="hj8i71fjm"/><path class="f7syx94iu"/><path class="x_7-iwawr"/><path class="kx-7x-bxf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:lamp" {...props}></Icon>
