<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pt-h2tx4u.css';
import '../../css/e/e40qhdb0j.css';
import '../../css/g/gpxdmfbec.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pt-h2tx4u"/><path class="e40qhdb0j"/><path class="gpxdmfbec"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:rss" {...props}></Icon>
