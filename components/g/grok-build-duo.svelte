<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l4pv0524g.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/euw_0nbng.css';
import '../../css/r/rdnm2xq2u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l4pv0524g secondary"/><g class="dt0cm9dhy primary"><path class="euw_0nbng"/><path class="rdnm2xq2u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:grok-build-duo" {...props}></Icon>
