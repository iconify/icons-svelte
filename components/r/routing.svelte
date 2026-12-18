<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/p/polf18b8w.css';
import '../../css/q/q1xg6ubmh.css';
import '../../css/a/awmgyrtdl.css';
import '../../css/y/yq1z683dn.css';
import '../../css/l/lvrx9lrpp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="polf18b8w"/><path class="q1xg6ubmh"/><path class="awmgyrtdl"/><path class="yq1z683dn"/><path class="lvrx9lrpp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:routing" {...props}></Icon>
