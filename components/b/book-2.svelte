<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n9mzm9qhh.css';
import '../../css/o/oj7uxbvhy.css';
import '../../css/c/c9mhkx8bg.css';
import '../../css/o/ojvu33bfb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n9mzm9qhh"/><path class="oj7uxbvhy"/><path class="c9mhkx8bg"/><path class="ojvu33bfb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:book-2" {...props}></Icon>
