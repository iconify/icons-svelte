<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fo-w2lb3n.css';
import '../../css/f/f2inf8bah.css';
import '../../css/d/dfbssmbfv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fo-w2lb3n"/><path class="f2inf8bah"/><path class="dfbssmbfv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:contactless" {...props}></Icon>
