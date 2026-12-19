<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vtyd84c3r.css';
import '../../css/w/wibkl7bvb.css';
import '../../css/q/qwuwo3dkw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vtyd84c3r"/><path class="wibkl7bvb"/><path class="qwuwo3dkw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-search-twotone" {...props}></Icon>
