<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hrgjjjcsx.css';
import '../../css/b/b8t7otk6l.css';
import '../../css/g/gj5j6cbpo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hrgjjjcsx"/><path class="b8t7otk6l"/><path class="gj5j6cbpo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-zoom-out-2-broken" {...props}></Icon>
