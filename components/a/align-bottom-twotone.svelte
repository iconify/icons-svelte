<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/joz7b5quj.css';
import '../../css/g/gkles7-9j.css';
import '../../css/s/snpzmv6mr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="joz7b5quj"/><path class="gkles7-9j"/><path class="snpzmv6mr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:align-bottom-twotone" {...props}></Icon>
