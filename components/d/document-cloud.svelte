<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/p02eo3bcx.css';
import '../../css/c/ckmyi-b5d.css';
import '../../css/k/krkg9ab3e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p02eo3bcx"/><path class="ckmyi-b5d"/><path class="krkg9ab3e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:document-cloud" {...props}></Icon>
