<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u34k7p6ll.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vcy4yzbxr.css';
import '../../css/v/v5wwi-bdo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary u34k7p6ll"/><g class="dt0cm9dhy primary"><path class="vcy4yzbxr"/><path class="v5wwi-bdo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:postgresql-duo" {...props}></Icon>
