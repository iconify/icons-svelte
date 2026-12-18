<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pr52f_b5y.css';
import '../../css/f/ftfleppyb.css';
import '../../css/l/lxgiclw3k.css';
import '../../css/t/tnvshusni.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="pr52f_b5y"><path class="ftfleppyb"/><path class="lxgiclw3k"/><path class="tnvshusni"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:wifi-medium" {...props}></Icon>
