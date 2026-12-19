<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/aks2unban.css';
import '../../css/f/fu8ng_azs.css';
import '../../css/n/ny08qeb9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="aks2unban"/><path class="fu8ng_azs"/><path class="ny08qeb9u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:filter-search" {...props}></Icon>
